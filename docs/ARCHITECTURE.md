# Architecture: CTF Arena

The stack rationale is in [ADR 0001](decisions/0001-nextjs-monolith-postgres.md). The requirement IDs refer to [REQUIREMENTS.md](REQUIREMENTS.md).

## 1. Overview

```
 Browser (React, Tailwind)
   │  HTML (RSC)  │ JSON /api/v1/*  │ SSE /api/v1/scoreboard/stream
   ▼              ▼                 ▼
 ┌──────────────────── Next.js app (Node runtime, 1 container) ────────────────────┐
 │  app/ (pages, server components)     app/api/v1/** (route handlers)             │
 │        │                                   │                                    │
 │        └──────────────► src/server/http (withHandler: auth, origin, errors) ◄───┘
 │                                   │                                              │
 │  src/server/services  (auth, teams, challenges, submissions, hints, scoreboard,  │
 │                        admin, import, audit)  ── pure TS, no Next imports       │
 │        │             │                  │                                        │
 │  security/ (flag HMAC, rate limit)   scoring/ (dynamic value)   events/ (bus) ──► SSE
 │        │                                                                          │
 │  db/ (Drizzle schema + postgres.js client)                                        │
 └────────┼──────────────────────────────────────────────────────────────────────────┘
          ▼
     PostgreSQL (Neon free tier in production, docker compose locally)
```

**Layering rule:** `app/**` → `server/http` → `server/services` → `server/{db,security,scoring,events}`.
Services never import from `next/*`. Route handlers contain no business logic.

## 2. Components

| Component | Path | Responsibility |
|---|---|---|
| Env config | `src/server/config/env.ts` | Parses `process.env` with zod at boot. Exports a typed `env`. Throws if anything is missing or weak. |
| DB | `src/server/db/{schema,client}.ts`, `drizzle/` | Schema, migrations, a pooled client, and `withTx` |
| HTTP wrapper | `src/server/http/{handler,errors,cookies}.ts` | `withHandler(opts, fn)`: parses the session from `Request` cookies, enforces `auth`/`admin`/`team`, checks `Origin` on mutations, maps `AppError` to JSON, and adds security headers |
| Auth | `src/server/auth/{password,session}.ts` | Argon2id hash and verify; create, lookup, touch and revoke sessions |
| Security | `src/server/security/{flag,rate-limit}.ts` | Flag normalise, HMAC and compare; fixed-window limiter and lockout |
| Scoring | `src/server/scoring/dynamic.ts` | Pure `challengeValue()` |
| Services | `src/server/services/*.ts` | Use cases (see §4) |
| Events | `src/server/events/bus.ts` | `ScoreEvents` interface plus the in-process implementation |
| UI | `src/app/**`, `src/components/**` | Pages and components. The client hook `useScoreboardStream` lives in `src/lib/` |
| Scripts | `scripts/*.ts` | `migrate`, `create-admin`, `seed` |

## 3. Data model (PostgreSQL)

Every `id` is a `uuid` (`gen_random_uuid()`) unless noted. Timestamps are `timestamptz` with `default now()`.

```
users        (id, username citext UNIQUE, email citext UNIQUE, password_hash text,
              role text CHECK in ('player','admin') DEFAULT 'player', team_id → teams NULL,
              banned bool DEFAULT false, created_at)
teams        (id, name citext UNIQUE, invite_code text UNIQUE, captain_id → users,
              hidden bool DEFAULT false, created_at)
sessions     (token_hash bytea PK, user_id → users ON DELETE CASCADE, created_at,
              last_seen_at, expires_at, ip inet, user_agent text)
challenges   (id, slug text UNIQUE, title, category text, description_md text, author text,
              attachments jsonb DEFAULT '[]', flag_hmac bytea NOT NULL,
              flag_case_insensitive bool DEFAULT false,
              scoring_type text CHECK in ('static','dynamic'),
              initial_value int CHECK > 0, minimum_value int CHECK > 0, decay int CHECK > 0,
              state text CHECK in ('hidden','visible') DEFAULT 'hidden', created_at, updated_at)
              -- CHECK minimum_value <= initial_value
hints        (id, challenge_id → challenges ON DELETE CASCADE, position int, content_md, cost int CHECK >= 0,
              UNIQUE(challenge_id, position))
hint_unlocks (team_id → teams, hint_id → hints ON DELETE CASCADE, user_id → users, created_at,
              PK(team_id, hint_id))
solves       (id, challenge_id → challenges ON DELETE CASCADE, team_id → teams, user_id → users,
              is_first_blood bool DEFAULT false, created_at,
              UNIQUE(challenge_id, team_id))
              -- partial unique index: UNIQUE(challenge_id) WHERE is_first_blood
submissions  (id bigserial, challenge_id, team_id, user_id, correct bool,
              provided_preview text NULL  -- ≤100 chars, wrong submissions only
              , ip inet, created_at)       -- index (team_id, challenge_id, created_at)
rate_limits  (key text, window_start timestamptz, count int, PK(key, window_start))
lockouts     (key text PK, until timestamptz)
audit_log    (id bigserial, actor_user_id uuid NULL, action text, target_type text NULL,
              target_id text NULL, ip inet NULL, metadata jsonb DEFAULT '{}', created_at)
              -- trigger audit_log_immutable: BEFORE UPDATE OR DELETE → RAISE EXCEPTION
settings     (key text PK, value jsonb)  -- ctf_start, ctf_end, registration_open, max_team_size
```

Team score (FR-SCORE-01) is computed by a query, not stored:
`Σ challengeValue(c, solveCount(c)) over team solves − Σ hint.cost over team unlocks`.
The scoreboard result is cached in memory and invalidated on every solve or unlock event.

## 4. Key flows

### 4.1 Flag submission (FR-FLAG-*, FR-SCORE-03)
1. `withHandler({ auth: 'team', mutation: true })` checks the session, the team and the `Origin`.
2. Check the event window (FR-FLAG-08).
3. Check the lockout for `lock:team:{teamId}:chal:{chalId}`, returning `429 LOCKED_OUT` while it is active.
4. Rate-limit `sub:team:{teamId}:chal:{chalId}` (10/60 s) and `sub:ip:{ip}` (30/60 s), returning `429 RATE_LIMITED` with `Retry-After`.
5. Load the visible challenge (`404` if it is hidden or missing). If the team already solved it, return `{ correct: true, alreadySolved: true }`.
6. `verifyFlag(input, challenge)` runs `timingSafeEqual(hmac(normalise(input)), flag_hmac)`.
7. **Wrong:** insert a submission with `provided_preview`. If there are ≥ 20 wrong answers in 10 min for this team and challenge, set a lockout and write an audit entry. Return `{ correct: false }`.
8. **Correct:** in a transaction, take `pg_advisory_xact_lock(hashtext('solve:' || challengeId))`, then `SELECT count(*)` of solves. `is_first_blood = (count = 0)`. Insert the solve and the submission, and commit. A `UNIQUE` violation means a concurrent solve by the same team, so treat it as `alreadySolved`.
9. After the commit, `bus.publish({ type: 'solve', ... })`. Return `{ correct: true, firstBlood, value }`.

### 4.2 Live scoreboard (FR-SCORE-04)
- `GET /api/v1/scoreboard/stream` (`export const runtime = 'nodejs'`, `dynamic = 'force-dynamic'`) returns a `ReadableStream` with `Content-Type: text/event-stream`, `Cache-Control: no-cache, no-transform` and `X-Accel-Buffering: no`.
- On connect, it sends `event: scoreboard` with a full snapshot (top 50 plus `version`).
- On a bus event, it sends `event: solve` immediately, then a debounced (500 ms) `event: scoreboard` snapshot.
- It sends the heartbeat comment `: ping` every 20 s. On `request.signal` abort, it unsubscribes and clears its timers.
- Each IP may hold at most 5 open streams, beyond which the server returns `429`.
- Client: `useScoreboardStream()` wraps `EventSource` (auto-reconnect) and polls `GET /api/v1/scoreboard` every 60 s as a fallback.

### 4.3 YAML import (FR-ADMIN-02)
`POST /api/v1/admin/import?dryRun=true|false` takes a `text/yaml` body of at most 512 KB.
It runs `yaml.parse` (`{ maxAliasCount: 50 }`, no custom tags), then a zod `ImportFileSchema`, then a diff against the DB by slug, returning `{ create: [...slugs], update: [...slugs], errors: [{ path, message }] }`.
A real import runs in one transaction, upserts the challenges and replaces each imported challenge's hints. Flags are HMAC'd before insert and the plaintext is discarded. The import is audited with its counts only (no flags).

## 5. API contracts (`/api/v1`)

All bodies are JSON unless stated otherwise. Mutations need a same-origin `Origin` header.
Errors use the envelope `{ "error": { "code": string, "message": string, "details"?: unknown } }`.

| Code | HTTP | When |
|---|---|---|
| `VALIDATION_ERROR` | 400 | zod failure (`details` = flattened issues) |
| `UNAUTHENTICATED` | 401 | No or expired session |
| `FORBIDDEN` | 403 | Wrong role, banned, bad `Origin`, or registration closed |
| `NO_TEAM` | 403 | Team required |
| `CTF_NOT_ACTIVE` | 403 | Outside the event window |
| `NOT_FOUND` | 404 | Missing or hidden resource |
| `CONFLICT` | 409 | Duplicate username, email or team name; team full; already in a team |
| `RATE_LIMITED` / `LOCKED_OUT` | 429 | Includes the `Retry-After` header |
| `INTERNAL` | 500 | Unexpected; the message is generic and the details are only logged |

### Auth
| Method & path | Auth | Request | Response |
|---|---|---|---|
| `POST /auth/register` | none | `{ username, email, password }` | `201 { user: PublicUser }` + `Set-Cookie` |
| `POST /auth/login` | none | `{ username, password }` | `200 { user }` + `Set-Cookie` · `401 UNAUTHENTICATED` (generic) |
| `POST /auth/logout` | user | — | `204` and the cookie cleared |
| `GET /auth/me` | optional | — | `200 { user: PublicUser \| null, team: TeamSummary \| null }` |

`PublicUser = { id, username, role, teamId }`. It never includes `email` (except in admin endpoints) or `password_hash`.
The login rate limit is `login:ip:{ip}` at 10 per 5 min plus `login:user:{username}` at 5 per 5 min.

### Teams
| Method & path | Auth | Request | Response |
|---|---|---|---|
| `POST /teams` | user, no team | `{ name }` | `201 { team, inviteCode }` |
| `POST /teams/join` | user, no team | `{ inviteCode }` | `200 { team }` · `404` for a bad code · `409` when the team is full |
| `GET /teams/:id` | none | — | `200 { team: { id, name, members: [{id, username}], score, solves: [...] } }` (`404` when hidden) |
| `GET /teams/me/invite` | team member | — | `200 { inviteCode }` |

### Challenges & hints
| Method & path | Auth | Request | Response |
|---|---|---|---|
| `GET /challenges` | user | — | `200 { challenges: [{ id, slug, title, category, value, solves, solvedByMyTeam }] }` |
| `GET /challenges/:id` | user | — | `200 { challenge: {..., descriptionMd, attachments, hints: [{ id, position, cost, unlocked, contentMd? }] } }` |
| `POST /challenges/:id/submit` | team | `{ flag: string(1..256) }` | `200 { correct, alreadySolved?, firstBlood?, value? }` |
| `POST /hints/:id/unlock` | team | — | `200 { hint: { id, contentMd, cost } }` (idempotent) |

### Scoreboard
| Method & path | Auth | Response |
|---|---|---|
| `GET /scoreboard` | none | `200 { version, standings: [{ rank, teamId, name, score, lastSolveAt, firstBloods }] }` |
| `GET /scoreboard/stream` | none | SSE events `scoreboard` (same shape as above), `solve` `{ teamName, challengeTitle, firstBlood, at }` |

### Admin (all require `role = admin`, and all mutations are audited)
| Method & path | Request | Response |
|---|---|---|
| `GET /admin/challenges` | — | all challenges, including hidden |
| `POST /admin/challenges` | `ChallengeInput` (includes plaintext `flag`) | `201 { challenge }` |
| `PATCH /admin/challenges/:id` | partial `ChallengeInput`; `flag` present means rotate | `200 { challenge }` |
| `DELETE /admin/challenges/:id` | — | `204` |
| `POST /admin/import?dryRun=` | `text/yaml` body | `200 ImportReport` |
| `GET /admin/submissions?teamId&challengeId&correct&cursor` | — | `200 { items, nextCursor }` |
| `PATCH /admin/users/:id` | `{ banned?, role? }` | `200 { user }` (`409` when demoting the last admin) |
| `PATCH /admin/teams/:id` | `{ hidden? }` | `200 { team }` |
| `GET /admin/settings` / `PUT /admin/settings` | `{ ctfStart, ctfEnd, registrationOpen, maxTeamSize }` | `200 { settings }` |
| `GET /admin/audit?action&cursor` | — | `200 { items, nextCursor }` |

## 6. Dependencies

| Package | Use | Licence |
|---|---|---|
| `next`, `react`, `react-dom` | App framework | MIT |
| `tailwindcss` 4 | Styling | MIT |
| `drizzle-orm`, `drizzle-kit`, `postgres` | DB access, migrations, driver | Apache-2.0 / Unlicense |
| `zod` | Validation | MIT |
| `@node-rs/argon2` | Password hashing | MIT |
| `yaml` | YAML import | ISC |
| `react-markdown` | Safe Markdown rendering | MIT |
| `vitest`, `@vitest/coverage-v8`, `@testing-library/react`, `jsdom` | Unit and component tests | MIT |
| `@playwright/test` | E2E | Apache-2.0 |
| `tsx` | Running TS scripts | MIT |

There are no other runtime dependencies without an ADR. Use Node's `crypto` for HMAC, random bytes and SHA-256.

## 7. YAML import format

```yaml
challenges:                         # 1..200 items
  - slug: warmup-base64             # ^[a-z0-9][a-z0-9-]{1,62}$ — upsert key
    title: Warm-up                  # 1..80
    category: crypto                # 1..32, lowercased
    author: club                    # optional
    description: "Markdown..."      # ≤ 10 000 chars
    flag: "CTF{hello}"              # 1..256; plaintext only in the file, never stored
    case_insensitive: false         # optional
    state: visible                  # hidden | visible (default hidden)
    attachments: ["https://..."]    # optional, https URLs only
    scoring:                        # static: { type: static, value: 100 }
      type: dynamic
      initial: 500
      minimum: 100                  # ≤ initial
      decay: 20                     # > 0
    hints:
      - { content: "...", cost: 50 } # position = list order
```

**Note for maintainers:** YAML files hold plaintext flags. Keep them in a **private** repository or out of Git entirely.

## 8. Error handling
- Services throw typed `AppError(code, message, details?)`. Everything else becomes `INTERNAL`.
- `withHandler` catches errors, logs them with a request id (`crypto.randomUUID()`, returned in the `X-Request-Id` header) and never echoes stack traces.
- Logs go to stdout as JSON lines and never include passwords, flags, session tokens or invite codes.
- The DB `UNIQUE` violation (`23505`) maps to `CONFLICT`, except on the solve path (see §4.1).
- The SSE route catches send-after-close errors and cleans up on abort.

## 9. Security model

### 9.1 Threats and controls (OWASP Top 10 2021 mapping)
| Threat | Control | Test (tests/security) |
|---|---|---|
| A01 Broken access control / IDOR | `withHandler` role and team guards. Services always scope by `session.teamId` and never trust a client-supplied team id. Hidden challenges return 404. | `access-control.test.ts` |
| A02 Cryptographic failures | Argon2id passwords, HMAC flags with a pepper of ≥ 32 bytes from env, SHA-256 session-token hashes, `Secure` cookies in production | `crypto.test.ts` |
| A03 Injection | Drizzle parameterised queries only (a lint rule bans the `sql.raw` call with user input), zod on all input, Markdown without raw HTML | `injection.test.ts`, `xss.test.tsx` |
| A04 Insecure design | Rate limits, lockouts, the event window, first blood via an advisory lock | `bruteforce.test.ts`, `first-blood-race.test.ts` |
| A05 Misconfiguration | Env validation at boot. Security headers: CSP (`default-src 'self'`; nonce for Next scripts), `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors 'none'`, HSTS in production | `headers.test.ts` |
| A07 Auth failures | Generic login errors, login rate limits, a new session id on login (no fixation), idle and absolute expiry, banned users rejected | `auth.test.ts` |
| A08 Integrity | YAML: size cap, alias cap, schema validation, transactional import | `import.test.ts` |
| A09 Logging failures | Append-only `audit_log` (trigger), secrets redacted from logs | `audit.test.ts` |
| CSRF | `SameSite=Lax` + an `Origin`/`Host` check against `APP_ORIGIN` on every non-GET request | `csrf.test.ts` |

### 9.2 Secrets
`DATABASE_URL`, `FLAG_PEPPER` (≥ 32 random bytes, base64) and `APP_ORIGIN` come from the environment. `.env.example` holds placeholders only.
**Rotating `FLAG_PEPPER` invalidates every stored flag**, so the challenges must be re-imported. This is documented in the README.

### 9.3 Trust boundaries
The browser is untrusted. Admins are trusted for content, but their input is still validated and escaped. The DB is trusted but assumed leakable, which is why flags are HMAC'd and session tokens hashed.

### 9.4 Stretch ST-01: per-team Docker instances (security note)
Starting containers requires access to a Docker daemon, and **access to the Docker socket is root on that host**. Rules for when this is built:
- It never runs on the platform host or the free PaaS. Use a separate, disposable VM that the platform calls over an authenticated API (a signed request carrying `teamId`, `challengeId` and a TTL).
- Containers run with a sandboxed runtime (gVisor `runsc`) or rootless Docker, `--read-only`, `--cap-drop=ALL`, `--security-opt no-new-privileges`, `--pids-limit`, CPU and memory limits, no host mounts, and a per-instance network with no access to the metadata or internal networks.
- Every instance has a hard TTL (e.g. 30 min), a per-team cap (1 at a time), and a global cap. A reaper removes expired instances.
- The flag is injected per instance, which allows optional per-team flags for detecting flag sharing.
- It costs money (a VM), so it is out of the $0 MVP.

## 10. Directory layout (to build)

```
.
├── src/
│   ├── app/
│   │   ├── layout.tsx, page.tsx (landing), globals.css
│   │   ├── (auth)/login/page.tsx, (auth)/register/page.tsx
│   │   ├── challenges/page.tsx, challenges/[id]/page.tsx
│   │   ├── scoreboard/page.tsx, team/page.tsx, teams/[id]/page.tsx
│   │   ├── admin/{page,challenges,import,submissions,users,audit,settings}/…
│   │   └── api/v1/…/route.ts         (one file per resource, see §5)
│   ├── components/                   (ChallengeCard, FlagForm, HintList, ScoreTable, SolveFeed, Markdown, …)
│   ├── lib/                          (api-client.ts, use-scoreboard-stream.ts, format.ts)
│   └── server/
│       ├── config/env.ts
│       ├── db/{schema.ts,client.ts}
│       ├── http/{handler.ts,errors.ts,cookies.ts,headers.ts}
│       ├── auth/{password.ts,session.ts}
│       ├── security/{flag.ts,rate-limit.ts}
│       ├── scoring/dynamic.ts
│       ├── events/bus.ts
│       ├── validation/schemas.ts
│       └── services/{auth,teams,challenges,submissions,hints,scoreboard,admin,import,audit,settings}.ts
├── drizzle/                          (generated SQL migrations + 0000_audit_trigger.sql)
├── scripts/{migrate.ts,create-admin.ts,seed.ts}
├── examples/challenges.yaml
├── tests/{unit,integration,security,e2e,helpers}/
├── .github/workflows/ci.yml
├── Dockerfile, docker-compose.yml, render.yaml, .env.example
├── vitest.config.ts, vitest.integration.config.ts, playwright.config.ts, drizzle.config.ts
└── docs/
```

## 11. Testing strategy

| Layer | Tool | Scope | Command |
|---|---|---|---|
| Unit | Vitest (node) | Pure modules: scoring, flag, schemas, YAML parse, errors, env | `npm test` |
| Component | Vitest + Testing Library (jsdom) | Markdown sanitising, FlagForm states, ScoreTable | `npm test` |
| Integration | Vitest, real Postgres | Services and route handlers called directly with `new Request(...)` | `npm run test:int` |
| Security | Vitest, real Postgres | The OWASP-mapped suite in §9.1 | `npm run test:int` (it lives in `tests/security`) |
| E2E | Playwright (Chromium) | Register → team → solve → live scoreboard; admin import | `npm run test:e2e` |

- **The DB for tests** is `docker compose up -d db` locally, and a `postgres:17` service container in CI. `tests/helpers/db.ts` migrates once per run and truncates all tables (except the migration table) before each file. The audit trigger is disabled only inside truncate via `session_replication_role = replica` in the test helper.
- **Determinism:** time comes from an injectable `clock` (`now(): Date`) passed to services, so tests use a fixed clock. The rate-limit window tests rely on the clock, not on sleeps.
- **Coverage gate:** at least 80% lines on `src/server/**` (NFR-05).
