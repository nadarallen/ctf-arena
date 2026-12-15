# CTF Arena

A lightweight, self-hostable **Jeopardy-style Capture The Flag platform** built for college security clubs.

> **Status: architecture/planning — implementation in progress.**
> Nothing below is shipped yet. Features and commands are the plan, not a description of working software.

## The problem

College clubs that run CTFs usually pick one of two paths:

- **Heavy platforms** such as CTFd: very capable, but a full Flask + database + Redis stack with a plugin ecosystem that is more than a 40-person club event needs. It is also hard to read end to end if you want to learn from it.
- **Google Forms + a spreadsheet**: free and fast, but there is no flag hashing, no rate limiting, no live scoreboard, and no record of who did what.

CTF Arena aims for the middle: a single deployable app backed by one PostgreSQL database. It runs on free tiers, takes challenges from a YAML file, and treats security as a feature (hashed flags, brute-force protection, an audit log and OWASP-minded tests). A security club's own platform should hold up to the people using it.

## Who it is for

- **Club organisers** who want to run a 1–3 day CTF for 20–300 players without paying for hosting.
- **Challenge authors** who want to keep challenges in Git as YAML and import them in one step.
- **Players** who want a clean board, hints, and a scoreboard that updates live.

## Planned features

| Area | Planned |
|---|---|
| Accounts | Username/password registration, server-side sessions (httpOnly cookies), teams with invite codes |
| Challenges | Categories, Markdown descriptions, static or **dynamic scoring** (value decays as more teams solve) |
| Hints | Ordered hints that cost points to unlock, charged per team |
| Flags | Stored only as **HMAC-SHA256 digests** with a server-side pepper, compared in constant time |
| Abuse protection | Per-team and per-IP **rate limits** on submissions and logins, with a temporary lockout after repeated wrong guesses |
| Scoreboard | **Live over Server-Sent Events**, with **first-blood** tracking per challenge |
| Admin panel | Manage challenges, hints, users and teams; view submissions; event start/end times |
| Import | **YAML challenge import** with dry-run validation |
| Audit | Append-only audit log of security-relevant actions |
| Testing | Vitest unit and integration tests, Playwright end-to-end tests, and an OWASP-mapped security test suite |
| Stretch | Per-team Docker challenge instances (separate host only; see the security note in `docs/ARCHITECTURE.md`) |

## How it differs from existing platforms

| | CTFd | rCTF | **CTF Arena (planned)** |
|---|---|---|---|
| Stack | Python/Flask, SQL DB + Redis | Node.js, PostgreSQL + Redis | Next.js (TypeScript), PostgreSQL only |
| Accounts | Users and teams modes | Team-token login (no per-user accounts) | Users inside teams, with password login |
| Live scoreboard | Refreshed by the client | Refreshed by the client | Pushed over SSE |
| Challenge source | Admin UI / ctfcli | Admin API / CLI tooling | YAML import with dry-run |
| Target | General purpose, plugin ecosystem | Large public CTFs | Small club events, $0 hosting, small enough to read |

CTF Arena is not trying to replace either one. It is a smaller, opinionated platform designed for a club event.

## Planned usage

> **Planned**: these commands will work once the milestones in `docs/plans/IMPLEMENTATION_PLAN.md` are done.

```bash
# planned
cp .env.example .env            # set DATABASE_URL, FLAG_PEPPER, APP_ORIGIN
docker compose up -d db         # local PostgreSQL
npm ci
npm run db:migrate
npm run admin:create -- --username admin
npm run dev                     # http://localhost:3000
```

Challenges will be written as YAML and imported from the admin panel:

```yaml
# planned format: see docs/ARCHITECTURE.md §7
challenges:
  - slug: warmup-base64
    title: Warm-up
    category: crypto
    description: "Decode me: `Q1RGe2hlbGxvfQ==`"
    flag: "CTF{hello}"
    scoring: { type: dynamic, initial: 500, minimum: 100, decay: 20 }
    hints:
      - { content: "It's a very common encoding.", cost: 50 }
```

## Documentation

- [Requirements](docs/REQUIREMENTS.md): MVP and stretch scope with stable IDs
- [Architecture](docs/ARCHITECTURE.md): components, API contracts, data model and security model
- [ADR 0001: stack](docs/decisions/0001-nextjs-monolith-postgres.md)
- [Implementation plan](docs/plans/IMPLEMENTATION_PLAN.md): milestones, tasks, tests and acceptance commands

## License

[MIT](LICENSE)
