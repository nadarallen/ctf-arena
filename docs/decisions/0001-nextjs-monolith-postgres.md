# ADR 0001: Next.js monolith (route handlers) + PostgreSQL, deployed on free tiers

- **Status:** Accepted
- **Date:** 2026-12-15
- **Requirements:** NFR-01, NFR-02, NFR-05, NFR-06, FR-SCORE-04, FR-FLAG-01

## Context

CTF Arena is a Jeopardy-style CTF platform for college clubs (see `docs/REQUIREMENTS.md`). The constraints:

- **$0 budget.** Free tiers only, and no credit card.
- **MVP in about 2–3 weeks of part-time work** (~60 h), built by a single developer.
- A **live scoreboard over SSE**, which needs long-lived HTTP responses.
- **PostgreSQL** storage, with teams, users and session auth.
- It must be a credible portfolio piece for backend, full-stack and security roles.

### Prior art

| Tool | What it is | Takeaway for us |
|---|---|---|
| **CTFd** | The de-facto open-source CTF platform. It runs on Python/Flask and SQLAlchemy (MySQL/MariaDB/Postgres/SQLite) with Redis for caching, and has user and team modes, dynamic-value challenges, hints with cost, plugins and themes. | Its feature set is the reference, and our dynamic-scoring curve follows the same quadratic-decay idea. It is heavier than a club needs, and its architecture is plugin-oriented rather than small. |
| **rCTF** (redpwn) | A Node.js platform built for large public CTFs. It uses PostgreSQL + Redis, team-token login with no per-user accounts, and dynamic scoring. | It shows that Postgres + Node scales well past club size. Its token-only auth suits anonymous public CTFs, but clubs want per-member accounts, so we keep users inside teams. |
| **kCTF** (Google) | Kubernetes-based infrastructure for hosting isolated challenge containers. It is not a scoreboard. | It is the model for stretch goal ST-01: challenge instances belong on separate, sandboxed infrastructure, never next to the platform. |

**How we differ:** we ship one deployable with one datastore (no Redis), push the scoreboard over SSE, keep challenges in Git as YAML with a dry-run import, keep an append-only audit log, and back the security claims with automated tests. The goal is small enough to read end to end.

## Decision drivers
1. Hosting cost and the number of deployables on free tiers.
2. Build time for one person in 2–3 weeks.
3. Long-lived SSE connections must work on the chosen host.
4. Testability: unit and integration tests in one runner.
5. Security surface: cookies, CSRF and CORS.

## Options considered

### Option A: Next.js App Router monolith; the API is Next route handlers (Node runtime)
- One TypeScript codebase. Pages are server components that call the service layer directly, and `/api/v1/*` route handlers expose the same services as JSON.
- One container, one origin: there is no CORS, the session cookie is first-party, and the CSRF defence is `SameSite=Lax` plus an `Origin` check.
- Vitest covers both UI logic and API/services. Route handlers are plain `(Request) => Response` functions, so integration tests call them directly.
- Risks: SSE needs the Node runtime (not Edge) and a host that allows long responses. In-process pub/sub ties live updates to a single instance (mitigated below).

### Option B: FastAPI backend + Next.js frontend
- Pydantic and the OpenAPI docs are excellent, and it shows a Python backend on the CV.
- It means **two deployables and two languages**. The free hosts would need two services, cross-origin cookies (`SameSite=None` and a CORS allow-list) or a proxy, plus duplicated types (or OpenAPI codegen), and two test stacks (pytest and Vitest).
- Estimated at +12–18 h in the MVP for the extra plumbing, CI matrix and deploy, which does not fit the 2–3 week budget.

### Hosting options (checked December 2026)
| Option | Fit |
|---|---|
| **Render free web service** | It runs a long-lived Node/Docker server, so SSE works. No card is needed according to Render's docs. It spins down after 15 min without inbound traffic, with roughly a 1 min cold start, and has 750 instance-hours a month. **Chosen for the app.** |
| Render free Postgres | It **expires 30 days after creation**, so it is **rejected** for anything but throwaway demos. |
| **Neon free Postgres** | No card, 1 GB storage per project, 100 CU-hours a month, and it scales to zero. **Chosen for the database.** |
| Vercel Hobby | Free, but route handlers run as serverless functions with execution-time caps. That is a poor fit for long-lived SSE, and in-process pub/sub would not work across invocations. **Rejected** for the server. |
| Fly.io | Free allowances were removed for new orgs in 2024. Reports in 2026 describe only a short trial credit. **Rejected** because it is not reliably $0 without a card. |

## Decision

**Option A.** Build a Next.js 16 (App Router, TypeScript strict, Tailwind CSS 4) monolith whose API is **route handlers on the Node runtime**, with:

| Concern | Choice | Why |
|---|---|---|
| DB access | **Drizzle ORM** + `drizzle-kit` migrations, `postgres` (postgres.js) driver | Typed SQL-like queries and plain SQL migrations under review, with no binary engine |
| Validation | **zod** | One schema set shared by API input, YAML import and forms |
| Passwords | **Argon2id** via `@node-rs/argon2` | OWASP-recommended. Prebuilt binaries, so no node-gyp |
| Sessions | Own implementation: a 32-byte random token whose SHA-256 is stored in `sessions` | Small, auditable, with no auth-library magic. Revocable server-side |
| Flags | `HMAC-SHA256(FLAG_PEPPER, normalised)` + `timingSafeEqual` | A leaked DB does not reveal flags without the pepper, and checking stays cheap at submit time (see below) |
| Rate limiting | Postgres fixed-window counters (`rate_limits` table, atomic upsert) | No Redis, so it stays $0 and needs one datastore. It holds at club scale (NFR-02) |
| Live updates | SSE route handler + an in-process `EventEmitter` bus behind an interface | Simple. ST-03 swaps in `LISTEN/NOTIFY` without touching callers |
| YAML | `yaml` package + zod | Precise error locations for the dry run |
| Markdown | `react-markdown` **without** `rehype-raw` | Raw HTML is ignored, so descriptions cannot inject scripts |
| Tests | Vitest (unit + integration against real Postgres), Playwright (e2e) | One runner for server and client logic |
| Deploy | Docker image → Render free web service; Neon free Postgres; GitHub Actions CI | All free, with no card |

### Why HMAC and not Argon2 for flags
Flags are high-entropy secrets chosen by admins, not human passwords, so a slow KDF adds CPU cost on every submission (rate-limited, but bursty at event start) for little gain. A keyed HMAC with a pepper that never sits in the database means a DB dump alone does not reveal flags. **Trade-off:** we cannot support regex flags. That is acceptable, and noted in the docs.

## Consequences

**Positive**
- There is one repo, one language, one container and one datastore, which keeps the MVP fast to build and simple to review.
- No CORS, and first-party cookies: a smaller security surface.
- The service layer has no Next.js imports (`next/headers` is not used inside services), so it is unit-testable.

**Negative / risks and mitigations**
- **Single-instance live updates.** The in-process bus works on one instance only. The free tier runs one instance anyway, and ST-03 documents the upgrade.
- **Render spin-down.** An SSE stream with no inbound traffic may be suspended. Clients reconnect (EventSource retry) and also poll `GET /scoreboard` every 60 s, which counts as inbound traffic. Organisers should open the site ~2 min before the start to warm it.
- **Neon cold start** (scale-to-zero) adds ~0.5–1 s to the first query after idle. It is acceptable.
- **No Python backend on the CV.** The security depth (sessions, HMAC, rate limits, audit trigger, OWASP tests) shows backend skill in TypeScript instead.

## Revisit when
- A real event needs more than one instance, which means implementing ST-03.
- Render or Neon free terms change. Alternatives: a self-hosted VPS with `docker compose`, or Koyeb/Northflank free tiers if they are available without a card.
