# Requirements: CTF Arena

IDs are stable. A requirement may be reworded or deferred, but its ID is never reused. Every task in
`docs/plans/IMPLEMENTATION_PLAN.md` names the IDs it satisfies.

Priority: **MVP** means it must ship in the first 2–3 week build. **Stretch** means it comes after the MVP.

## 1. Functional: MVP

### Accounts and sessions
| ID | Requirement |
|---|---|
| FR-AUTH-01 | A visitor can register with a username (3–32 chars, `[a-zA-Z0-9_-]`), an email and a password (min 10 chars, max 128) while registration is open. |
| FR-AUTH-02 | Passwords are stored only as Argon2id hashes. |
| FR-AUTH-03 | Login creates a server-side session. The browser holds only a random opaque token in an `httpOnly`, `Secure` (in production), `SameSite=Lax` cookie. The database stores only the SHA-256 of the token. |
| FR-AUTH-04 | Logout deletes the session row. Sessions expire after 7 days absolute and 24 hours idle. |
| FR-AUTH-05 | Login failure returns one generic message whether or not the user exists. |
| FR-AUTH-06 | Users have a role of `player` or `admin`. The first admin is created by a CLI script, never through the web UI. |

### Teams
| ID | Requirement |
|---|---|
| FR-TEAM-01 | A logged-in user without a team can create a team (unique name) and becomes its captain. |
| FR-TEAM-02 | Creating a team returns an invite code (shown to members of that team only). Others join with it. The maximum team size is configurable (default 4). |
| FR-TEAM-03 | Solves, hint unlocks and score belong to the team. A user must be in a team to submit flags or unlock hints. |
| FR-TEAM-04 | A public team page lists the team's members, score and solves. |

### Challenges, scoring, hints
| ID | Requirement |
|---|---|
| FR-CHAL-01 | A challenge has a slug, title, category, Markdown description, author, a state (`hidden`/`visible`) and an optional list of attachment URLs. |
| FR-CHAL-02 | Players see only `visible` challenges, grouped by category, each with its current value, solve count and whether their team solved it. |
| FR-CHAL-03 | Static scoring: the value is fixed. |
| FR-CHAL-04 | Dynamic scoring: `value(n) = max(minimum, ceil(initial + (minimum − initial) / decay² × max(n − 1, 0)²))`, where `n` is the number of solving teams. The value applies retroactively to every solver. |
| FR-CHAL-05 | Markdown is rendered without raw HTML, so script injection through descriptions is impossible. |
| FR-HINT-01 | A challenge has 0..n ordered hints, each with a cost ≥ 0. |
| FR-HINT-02 | Unlocking a hint is per team, idempotent, and deducts its cost from the team score (even if the team never solves the challenge). Locked hints show only their cost. |

### Flags and submissions
| ID | Requirement |
|---|---|
| FR-FLAG-01 | Flags are stored only as `HMAC-SHA256(FLAG_PEPPER, normalised_flag)`. Plaintext flags never reach the database, logs or API responses. |
| FR-FLAG-02 | Each challenge's flag is either case-sensitive (default) or case-insensitive. Normalisation trims surrounding whitespace, and also lowercases for case-insensitive flags. |
| FR-FLAG-03 | Comparison uses `crypto.timingSafeEqual`. |
| FR-FLAG-04 | Every submission is recorded with team, user, challenge, correctness, IP and time. Wrong submissions keep a truncated copy (≤ 100 chars) for admin review. Correct ones keep no plaintext. |
| FR-FLAG-05 | Rate limit: at most 10 submissions per team per challenge per minute and 30 per IP per minute. Excess returns `429` with `Retry-After`. |
| FR-FLAG-06 | Brute-force lockout: 20 wrong submissions by a team on one challenge within 10 minutes locks that team out of that challenge for 10 minutes. The lockout is audited. |
| FR-FLAG-07 | Submitting a flag for an already-solved challenge returns `alreadySolved: true` and records nothing new. |
| FR-FLAG-08 | Submissions are rejected outside the event window (`ctf_start`..`ctf_end`) unless the user is an admin. |

### Scoreboard
| ID | Requirement |
|---|---|
| FR-SCORE-01 | Team score = Σ current value of solved challenges − Σ unlocked hint costs. |
| FR-SCORE-02 | Ranking: higher score first. A tie goes to the team that reached its score earlier (time of its last solve). Hidden teams and admins are excluded. |
| FR-SCORE-03 | The first team to solve a challenge is recorded as its **first blood**, exactly once, even under concurrent correct submissions. |
| FR-SCORE-04 | `GET /api/v1/scoreboard/stream` pushes scoreboard updates over SSE within 2 s of a solve, with a heartbeat at least every 25 s. The client reconnects automatically and falls back to polling. |
| FR-SCORE-05 | The scoreboard page shows rank, team, score and first-blood badges, and a live feed of recent solves. |

### Admin
| ID | Requirement |
|---|---|
| FR-ADMIN-01 | Admins can create, edit, hide/show and delete challenges and hints, and set or rotate a flag (the new plaintext is entered and only its HMAC is stored). |
| FR-ADMIN-02 | Admins can import challenges from YAML. A dry run validates and reports the creates and updates without writing. A real import is transactional (all or nothing) and upserts by slug. |
| FR-ADMIN-03 | Admins can list and filter submissions by team, challenge and correctness. |
| FR-ADMIN-04 | Admins can ban or unban users, hide or unhide teams, and promote or demote roles (but cannot demote the last admin). |
| FR-ADMIN-05 | Admins can set the event settings: `ctf_start`, `ctf_end`, `registration_open` and `max_team_size`. |
| FR-ADMIN-06 | Admins can view the audit log, paginated and filterable by action. |

### Audit
| ID | Requirement |
|---|---|
| FR-AUDIT-01 | The audit log records: register, login success and failure, logout, team create/join, every admin mutation, imports, flag rotations, rate-limit lockouts, and bans. |
| FR-AUDIT-02 | The log is append-only. A database trigger rejects `UPDATE` and `DELETE` on `audit_log`. |

## 2. Functional: stretch

| ID | Requirement |
|---|---|
| ST-01 | Per-team Docker challenge instances, started on demand with a TTL. They run only on a separate, isolated host. See ARCHITECTURE §9.4. |
| ST-02 | Scoreboard freeze: after `freeze_at`, the public scoreboard stops updating and admins still see live data. |
| ST-03 | Multi-instance SSE fan-out through PostgreSQL `LISTEN/NOTIFY`, replacing the in-process bus. |
| ST-04 | CTFtime-compatible JSON scoreboard export. |
| ST-05 | Prerequisite (unlock-after) challenges. |
| ST-06 | TOTP two-factor authentication for admin accounts. |
| ST-07 | Score-over-time chart for the top 10 teams. |
| ST-08 | Email verification and password reset (needs a free SMTP or transactional-email tier). |

## 3. Non-functional

| ID | Requirement | Target |
|---|---|---|
| NFR-01 | Cost | $0: free tiers and OSI-licensed dependencies only, and no credit card required. |
| NFR-02 | Scale | 300 users, 100 teams, 60 challenges, and 50 submissions/s burst on one free-tier instance. |
| NFR-03 | Latency | p95 below 300 ms for the API (excluding cold start). SSE solve-to-client below 2 s. |
| NFR-04 | Security | OWASP ASVS L1-minded. Each item in ARCHITECTURE §9 has at least one automated test. |
| NFR-05 | Tests | Every task ships unit tests. `npm test` and `npm run test:int` pass in CI. Line coverage is at least 80% on `src/server/**`. |
| NFR-06 | Portability | Runs locally with `docker compose` (Postgres) and Node 22 LTS or newer. Deploys as one container. |
| NFR-07 | Accessibility | Keyboard-navigable core flows, and the colour contrast meets WCAG AA. |
| NFR-08 | Config | All secrets come from environment variables, validated at startup. The app refuses to boot when one is missing or weak. |

## 4. Out of scope
- Payment, ticketing, or multi-event hosting from one instance.
- OAuth/social login (it may come after the MVP).
- Running untrusted challenge containers on the same host as the platform.

## Change log
- 2026-12-15: Initial requirements (MVP + stretch).
