# Implementation plan: CTF Arena

Work **milestone by milestone, task by task, in order**. Tick a task's checkbox only when its acceptance
command passes and its definition of done is met. Requirement IDs refer to `docs/REQUIREMENTS.md`, and section
numbers (§) refer to `docs/ARCHITECTURE.md`.

**MVP estimate: 62 h** (M0–M9), roughly 2.5–3 weeks at 20–25 h/week.

## Definition of done: applies to every task
1. The listed files exist, with the listed exported signatures (names and types may gain fields, never lose them).
2. The named tests exist, assert what is described, and pass. New logic without a test is not done.
3. `npm run lint && npm run typecheck` pass.
4. There are no secrets, personal paths or real flags in committed files. The config comes from env (`src/server/config/env.ts`).
5. The checkbox is ticked in this file in the same commit.

## Progress

| Milestone | Hours | Status |
|---|---|---|
| M0 Scaffold & tooling | 4 | ☐ |
| M1 Data layer | 5 | ☐ |
| M2 Auth, sessions, teams | 9 | ☐ |
| M3 Challenges, flags, scoring, hints | 10 | ☐ |
| M4 Scoreboard & SSE | 5 | ☐ |
| M5 Admin API, YAML import, audit | 8 | ☐ |
| M6 Player & admin UI | 8 | ☐ |
| M7 Security suite & E2E | 6 | ☐ |
| M8 CI & free deploy | 4 | ☐ |
| M9 Demo & README screenshots | 3 | ☐ |
| **MVP total** | **62** | |
| S Stretch (after the MVP) | ~30+ | ☐ |

---

## M0: Scaffold & tooling (4 h)

### - [ ] T0.1 Next.js app + tooling
- **Files:** `package.json`, `tsconfig.json` (strict, `noUncheckedIndexedAccess`), `next.config.ts`, `eslint.config.mjs`, `postcss.config.mjs`, `src/app/{layout.tsx,page.tsx,globals.css}`, `vitest.config.ts`, `vitest.integration.config.ts`, `playwright.config.ts`, `.env.example`, `docker-compose.yml` (service `db`: `postgres:17`, port 5432, named volume).
- **Behaviour:** Next 16 App Router + Tailwind 4. Node ≥ 22 (`engines`). npm scripts: `dev`, `build`, `start`, `lint`, `typecheck` (`tsc --noEmit`), `test` (unit + component), `test:int`, `test:e2e`, `db:generate`, `db:migrate`, `admin:create`, `seed`. `vitest.config.ts` includes `tests/unit/**` and `tests/component/**`. The integration config includes `tests/integration/**` and `tests/security/**` with `fileParallelism: false`.
- **Tests:** `tests/unit/smoke.test.ts › "test runner works"` asserts `1 + 1 === 2` (it is deleted once real tests exist).
- **Edge cases:** none.
- **Acceptance:** `npm ci && npm run lint && npm run typecheck && npm test && npm run build`
- **Done when:** the landing page renders "CTF Arena" in `npm run dev`.

### - [ ] T0.2 Env config
- **Files:** `src/server/config/env.ts`, `tests/unit/env.test.ts`
- **Signatures:** `export function parseEnv(src: Record<string, string | undefined>): Env;` and `export const env: Env` (lazy getter calling `parseEnv(process.env)`).
  `Env = { DATABASE_URL: string; FLAG_PEPPER: Buffer; APP_ORIGIN: string; NODE_ENV: 'development'|'test'|'production'; SESSION_TTL_HOURS: number /*168*/; SESSION_IDLE_HOURS: number /*24*/ }`
- **Behaviour:** zod-validates. `FLAG_PEPPER` is base64 and must decode to ≥ 32 bytes. `APP_ORIGIN` must be a URL with no path. Throws `Error('Invalid environment: <keys>')` and never prints the values.
- **Tests (`env.test.ts`):**
  - `"parses a valid env"`: returns the typed object, and `FLAG_PEPPER` is a 32-byte Buffer.
  - `"rejects a short pepper"`: a 16-byte pepper throws, and the message names `FLAG_PEPPER`.
  - `"rejects a missing DATABASE_URL"`
  - `"does not leak values in error"`: the error message does not contain the bad pepper string.
  - `"applies defaults"`: the TTLs default to 168 and 24.
- **Edge cases:** a trailing slash on `APP_ORIGIN` is normalised away. A non-base64 pepper is rejected.
- **Acceptance:** `npx vitest run tests/unit/env.test.ts`

---

## M1: Data layer (5 h)

### - [ ] T1.1 Drizzle schema + migrations
- **Files:** `src/server/db/schema.ts`, `src/server/db/client.ts`, `drizzle.config.ts`, `drizzle/*` (generated), `drizzle/<n>_audit_trigger.sql` (custom migration), `scripts/migrate.ts`
- **Signatures:** `export const db: PostgresJsDatabase<typeof schema>;` · `export async function withTx<T>(fn: (tx: Tx) => Promise<T>): Promise<T>;` · `export async function closeDb(): Promise<void>;`
- **Behaviour:** the tables, constraints and indexes exactly as in §3, including the `citext` extension, the partial unique index for first blood, the `audit_log_immutable` trigger, and the `settings` seed rows (`registration_open=true`, `max_team_size=4`, `ctf_start=null`, `ctf_end=null`). Pool max 10.
- **Tests (`tests/integration/schema.test.ts`):**
  - `"migrations apply on empty db"`: every table in §3 exists.
  - `"username is case-insensitive unique"`: inserting `Alice` then `alice` throws `23505`.
  - `"solves unique per team+challenge"`
  - `"only one first blood per challenge"`: a second `is_first_blood=true` row for the same challenge throws.
  - `"audit_log rejects UPDATE and DELETE"`: both throw, and the row is unchanged.
  - `"minimum_value <= initial_value check"`
- **Edge cases:** re-running the migrations is a no-op.
- **Acceptance:** `docker compose up -d db && npm run db:migrate && npx vitest run -c vitest.integration.config.ts tests/integration/schema.test.ts`

### - [ ] T1.2 Test helpers + clock
- **Files:** `tests/helpers/db.ts`, `tests/helpers/factories.ts`, `tests/helpers/request.ts`, `src/server/clock.ts`
- **Signatures:** `export interface Clock { now(): Date }` · `export const systemClock: Clock` · `export function fixedClock(d: Date): Clock & { advance(ms: number): void }` · `resetDb(): Promise<void>` · `makeUser(opts?)`, `makeTeam(opts?)`, `makeChallenge(opts?)` (each returns its row and the plaintext flag) · `jsonRequest(method, url, body?, { cookie?, origin? }): Request`
- **Behaviour:** `resetDb` truncates every table except the migration table and re-seeds `settings`. The audit trigger is bypassed only for truncation.
- **Tests (`tests/unit/clock.test.ts`):** `"fixedClock advances"` asserts that `advance(1000)` moves `now()` forward by 1 s.
- **Acceptance:** `npx vitest run tests/unit/clock.test.ts && npx vitest run -c vitest.integration.config.ts tests/integration/schema.test.ts`

---

## M2: Auth, sessions, teams (9 h)

### - [ ] T2.1 Errors + HTTP wrapper
- **Files:** `src/server/http/errors.ts`, `src/server/http/handler.ts`, `src/server/http/cookies.ts`, `src/server/http/headers.ts`, `tests/unit/errors.test.ts`, `tests/unit/handler.test.ts`
- **Signatures:**
  - `export class AppError extends Error { constructor(public code: ErrorCode, message: string, public details?: unknown, public retryAfterSec?: number) }`
  - `export function toResponse(e: unknown, requestId: string): Response`
  - `export function withHandler<P>(opts: { auth?: 'none'|'optional'|'user'|'team'|'admin'; mutation?: boolean }, fn: (ctx: Ctx<P>) => Promise<Response>): (req: Request, route: { params: Promise<P> }) => Promise<Response>`
  - `Ctx<P> = { req: Request; params: P; session: SessionCtx | null; ip: string; requestId: string; clock: Clock }`
- **Behaviour:** the error envelope and status map from §5. `mutation: true` requires `Origin === env.APP_ORIGIN`, otherwise `403 FORBIDDEN`. The IP comes from the first `x-forwarded-for` entry only when `TRUST_PROXY=1`, otherwise it is `0.0.0.0`. Every response gets the security headers (§9.1 A05) and `X-Request-Id`. Unknown errors give `500 INTERNAL` with a generic message and are logged with the request id.
- **Tests:**
  - `errors.test.ts › "maps each code to status"`: a table-driven check over every code.
  - `errors.test.ts › "INTERNAL hides message"`: `new Error('db password=x')` gives a body without `password`.
  - `errors.test.ts › "RATE_LIMITED sets Retry-After"`
  - `handler.test.ts › "rejects mutation with foreign Origin"`: 403.
  - `handler.test.ts › "rejects mutation with missing Origin"`: 403.
  - `handler.test.ts › "adds security headers"`: CSP, nosniff and X-Request-Id are present.
  - `handler.test.ts › "auth:user without cookie → 401"` (the session lookup is stubbed).
- **Edge cases:** malformed JSON gives `400 VALIDATION_ERROR`. A body over 64 KB gives `400`.
- **Acceptance:** `npx vitest run tests/unit/errors.test.ts tests/unit/handler.test.ts`

### - [ ] T2.2 Passwords + sessions
- **Files:** `src/server/auth/password.ts`, `src/server/auth/session.ts`, `tests/unit/password.test.ts`, `tests/integration/session.test.ts`
- **Signatures:** `hashPassword(pw: string): Promise<string>` · `verifyPassword(hash: string, pw: string): Promise<boolean>` · `createSession(userId: string, meta: { ip: string; ua: string }, clock: Clock): Promise<{ token: string; expiresAt: Date }>` · `getSession(token: string, clock: Clock): Promise<SessionCtx | null>` · `revokeSession(token: string): Promise<void>` · `revokeAllForUser(userId: string): Promise<void>` · `sessionCookie(token, expiresAt): string` · `clearSessionCookie(): string`
- **Behaviour:** Argon2id (memoryCost 19456 KiB, timeCost 2, parallelism 1). The token is 32 random bytes in base64url, and the DB stores `sha256(token)`. `getSession` returns null if the session has expired, has been idle longer than `SESSION_IDLE_HOURS`, or the user is banned. Otherwise it updates `last_seen_at`, at most once a minute. The cookie is `ctf_session` with `HttpOnly; Path=/; SameSite=Lax`, plus `Secure` in production.
- **Tests:**
  - `password.test.ts › "hash is argon2id and verifies"`: the hash starts with `$argon2id$`, and verifying returns true.
  - `password.test.ts › "wrong password fails"`
  - `password.test.ts › "same password hashes differently"`: a salted hash.
  - `session.test.ts › "db stores only token hash"`: the raw token appears in no column.
  - `session.test.ts › "expires after absolute TTL"`: after advancing the clock 169 h, the lookup returns null.
  - `session.test.ts › "expires after idle"`: after advancing 25 h without a lookup, it returns null.
  - `session.test.ts › "banned user session is invalid"`
  - `session.test.ts › "revoke deletes row"`
  - `password.test.ts › "cookie flags"`: the cookie string has HttpOnly and SameSite=Lax, and has Secure when NODE_ENV is production.
- **Edge cases:** an empty token or a garbage token returns null without throwing.
- **Acceptance:** `npx vitest run tests/unit/password.test.ts && npx vitest run -c vitest.integration.config.ts tests/integration/session.test.ts`

### - [ ] T2.3 Rate limiter + lockout
- **Files:** `src/server/security/rate-limit.ts`, `tests/integration/rate-limit.test.ts`
- **Signatures:** `hit(key: string, limit: number, windowSec: number, clock: Clock): Promise<{ allowed: boolean; remaining: number; retryAfterSec: number }>` · `assertLimit(key, limit, windowSec, clock): Promise<void>` (throws `AppError('RATE_LIMITED', …, retryAfterSec)`) · `setLockout(key: string, untilSec: number, clock): Promise<void>` · `assertNotLocked(key, clock): Promise<void>` (throws `LOCKED_OUT`) · `purgeExpired(clock): Promise<number>`
- **Behaviour:** a fixed window: `window_start = floor(now / window)`. A single atomic `INSERT … ON CONFLICT DO UPDATE SET count = count + 1 RETURNING count`. `retryAfterSec` is the number of seconds until the window ends.
- **Tests:**
  - `"allows up to limit then blocks"`: with limit 3, hits 1–3 are allowed and the 4th is blocked.
  - `"resets in next window"`: advancing the clock by the window allows again.
  - `"keys are independent"`
  - `"concurrent hits are counted exactly"`: 20 parallel `hit` calls with limit 10 give exactly 10 allowed.
  - `"retryAfter is seconds to window end"`
  - `"lockout blocks until expiry"`
- **Edge cases:** clock skew at the window boundary, and very long keys (hash keys longer than 200 chars with SHA-256).
- **Acceptance:** `npx vitest run -c vitest.integration.config.ts tests/integration/rate-limit.test.ts`

### - [ ] T2.4 Auth service + routes, audit service
- **Files:** `src/server/validation/schemas.ts`, `src/server/services/audit.ts`, `src/server/services/settings.ts`, `src/server/services/auth.ts`, `src/app/api/v1/auth/{register,login,logout,me}/route.ts`, `scripts/create-admin.ts`, `tests/unit/schemas.test.ts`, `tests/integration/auth.test.ts`
- **Signatures:** `audit(entry: { actorUserId?: string; action: AuditAction; targetType?: string; targetId?: string; ip?: string; metadata?: Record<string, unknown> }, tx?: Tx): Promise<void>` · `getSettings(): Promise<Settings>` · `register(input: RegisterInput, meta, clock): Promise<{ user: PublicUser; token: string; expiresAt: Date }>` · `login(input: LoginInput, meta, clock): Promise<{ user; token; expiresAt }>` · `logout(token): Promise<void>` · `toPublicUser(row): PublicUser`
- **Behaviour:** the schemas follow FR-AUTH-01. `register` returns 403 when `registration_open=false` and 409 on a duplicate username or email. `login` applies the rate limits from §5. When the user is missing, it still runs a dummy Argon2 verify so the timing is roughly the same, then throws `UNAUTHENTICATED('Invalid username or password')`. A banned user gets 403. Both are audited (`auth.register`, `auth.login.success`, `auth.login.failure` with the username attempted, never the password). `create-admin` reads the password from stdin or the `ADMIN_PASSWORD` env and refuses a password under 12 chars.
- **Tests:**
  - `schemas.test.ts › "username charset and length"`, `"password length bounds"`, `"email format"`.
  - `auth.test.ts › "register sets cookie and returns PublicUser"`: no `password_hash` or `email` key in the body.
  - `auth.test.ts › "duplicate username → 409"` (with different case too).
  - `auth.test.ts › "registration closed → 403"`
  - `auth.test.ts › "login unknown user and wrong password give identical body"`
  - `auth.test.ts › "login rate limited after 5 per user"`: the 6th attempt is a 429 with `Retry-After`.
  - `auth.test.ts › "login rotates session"`: two logins give different tokens, and both are valid until logout.
  - `auth.test.ts › "logout invalidates token"`: `/me` returns `user: null`.
  - `auth.test.ts › "audit rows written for register/login/failure"`
- **Edge cases:** a Unicode homoglyph username is rejected by the charset. A 10 KB password is rejected before hashing.
- **Acceptance:** `npx vitest run tests/unit/schemas.test.ts && npx vitest run -c vitest.integration.config.ts tests/integration/auth.test.ts`

### - [ ] T2.5 Teams
- **Files:** `src/server/services/teams.ts`, `src/app/api/v1/teams/route.ts`, `src/app/api/v1/teams/join/route.ts`, `src/app/api/v1/teams/[id]/route.ts`, `src/app/api/v1/teams/me/invite/route.ts`, `tests/integration/teams.test.ts`
- **Signatures:** `createTeam(userId: string, name: string): Promise<{ team: TeamSummary; inviteCode: string }>` · `joinTeam(userId: string, inviteCode: string): Promise<TeamSummary>` · `getPublicTeam(id: string): Promise<PublicTeam>` · `getInvite(userId: string): Promise<string>`
- **Behaviour:** the invite code is 16 random bytes in base64url. Both create and join run in a transaction that locks the team row (`SELECT … FOR UPDATE`) when checking its size against `max_team_size`. Both are audited.
- **Tests:**
  - `"create makes user captain and member"`
  - `"user already in team cannot create or join"`: 409.
  - `"join with valid code"`
  - `"join with bad code → 404"`
  - `"team full → 409"`, and `"concurrent joins never exceed max size"`: 5 parallel joins into a team with room for 1 give exactly 1 success.
  - `"invite visible only to members"`: a non-member gets 403 or 404.
  - `"hidden team → 404 publicly"`
- **Acceptance:** `npx vitest run -c vitest.integration.config.ts tests/integration/teams.test.ts`

---

## M3: Challenges, flags, scoring, hints (10 h)

### - [ ] T3.1 Dynamic scoring (pure)
- **Files:** `src/server/scoring/dynamic.ts`, `tests/unit/scoring.test.ts`
- **Signatures:** `export function challengeValue(c: { scoringType: 'static'|'dynamic'; initialValue: number; minimumValue: number; decay: number }, solveCount: number): number`
- **Behaviour:** FR-CHAL-03 and FR-CHAL-04. Static scoring returns `initialValue`.
- **Tests:**
  - `"static returns initial regardless of solves"`
  - `"dynamic: 0 and 1 solves give initial"`
  - `"dynamic: reaches minimum at decay+1 solves"`: with initial 500, min 100 and decay 20, solve 21 gives 100.
  - `"dynamic: never below minimum"`: 1000 solves give 100.
  - `"dynamic: monotonic non-increasing"`: a property check over n from 0 to 200.
  - `"dynamic: known value"`: with initial 500, min 100, decay 20 and n = 11, the value is `ceil(500 − 400/400 × 100) = 400`.
- **Edge cases:** `decay=1`, `initial=minimum`, and a negative `solveCount` (treated as 0).
- **Acceptance:** `npx vitest run tests/unit/scoring.test.ts`

### - [ ] T3.2 Flag hashing (pure)
- **Files:** `src/server/security/flag.ts`, `tests/unit/flag.test.ts`
- **Signatures:** `normaliseFlag(raw: string, caseInsensitive: boolean): string` · `hashFlag(raw: string, caseInsensitive: boolean, pepper: Buffer): Buffer` · `verifyFlag(raw: string, stored: Buffer, caseInsensitive: boolean, pepper: Buffer): boolean`
- **Behaviour:** FR-FLAG-01 through FR-FLAG-03. Trim, lowercase when case-insensitive, NFC normalise, then HMAC-SHA256. Verify uses `timingSafeEqual` and returns false (never throws) when the lengths differ.
- **Tests:**
  - `"correct flag verifies"`, `"wrong flag fails"`
  - `"surrounding whitespace ignored"`
  - `"case-sensitive by default"`: `ctf{a}` does not match `CTF{a}`.
  - `"case-insensitive option"`
  - `"different pepper → different digest"`
  - `"digest does not contain plaintext"`: the hex or utf8 of the digest does not include the flag.
  - `"uses timingSafeEqual"`: a `vi.spyOn(crypto, 'timingSafeEqual')` is called.
- **Acceptance:** `npx vitest run tests/unit/flag.test.ts`

### - [ ] T3.3 Challenge read APIs
- **Files:** `src/server/services/challenges.ts`, `src/app/api/v1/challenges/route.ts`, `src/app/api/v1/challenges/[id]/route.ts`, `tests/integration/challenges.test.ts`
- **Signatures:** `listChallenges(teamId: string | null): Promise<ChallengeListItem[]>` · `getChallenge(id: string, teamId: string | null): Promise<ChallengeDetail>` · `solveCounts(): Promise<Map<string, number>>`
- **Behaviour:** FR-CHAL-01, FR-CHAL-02 and FR-HINT-01. Only `visible` challenges are returned. The value comes from `challengeValue` with the current solve count. Locked hints include `cost` but never `contentMd`. The response **never** includes `flag_hmac`.
- **Tests:**
  - `"lists only visible"`
  - `"hidden detail → 404"`
  - `"value reflects solve count"`
  - `"solvedByMyTeam true only for own team"`
  - `"locked hint hides content"`
  - `"response never contains flag_hmac"`: a JSON-stringified response does not include `flag`.
- **Acceptance:** `npx vitest run -c vitest.integration.config.ts tests/integration/challenges.test.ts`

### - [ ] T3.4 Submission service + route
- **Files:** `src/server/services/submissions.ts`, `src/server/events/bus.ts`, `src/app/api/v1/challenges/[id]/submit/route.ts`, `tests/integration/submissions.test.ts`, `tests/unit/bus.test.ts`
- **Signatures:** `submitFlag(args: { userId: string; teamId: string; challengeId: string; flag: string; ip: string; isAdmin: boolean }, clock: Clock): Promise<SubmitResult>` · `SubmitResult = { correct: boolean; alreadySolved?: boolean; firstBlood?: boolean; value?: number }` · `interface ScoreEvents { publish(e: ScoreEvent): void; subscribe(fn: (e: ScoreEvent) => void): () => void }` · `export const bus: ScoreEvents`
- **Behaviour:** exactly the steps in §4.1 (window → lockout → rate limits → solved? → verify → record → publish). The bus is a singleton on `globalThis` (so it survives hot reload) with a maximum of 1000 listeners.
- **Tests:**
  - `bus.test.ts › "subscribe receives published"`, `"unsubscribe stops delivery"`
  - `submissions.test.ts › "correct flag creates solve and first blood"`
  - `submissions.test.ts › "second team solve is not first blood"`
  - `submissions.test.ts › "concurrent correct submissions from 5 teams → exactly one first blood"` (`Promise.all`)
  - `submissions.test.ts › "same team concurrent correct → one solve, others alreadySolved"`
  - `submissions.test.ts › "wrong flag stores ≤100 char preview; correct stores none"`
  - `submissions.test.ts › "11th submission in a minute → 429"`
  - `submissions.test.ts › "20 wrong in 10 min → LOCKED_OUT and audit row"`
  - `submissions.test.ts › "outside event window → CTF_NOT_ACTIVE; admin bypasses"`
  - `submissions.test.ts › "publishes solve event after commit only"`: a failed transaction publishes nothing.
  - `submissions.test.ts › "user without team → NO_TEAM"` (through the route).
- **Edge cases:** a flag of 0 or more than 256 chars gives 400. A hidden challenge gives 404 (not 403, to avoid leaking that it exists). A banned user mid-session gets 401.
- **Acceptance:** `npx vitest run tests/unit/bus.test.ts && npx vitest run -c vitest.integration.config.ts tests/integration/submissions.test.ts`

### - [ ] T3.5 Hint unlocks
- **Files:** `src/server/services/hints.ts`, `src/app/api/v1/hints/[id]/unlock/route.ts`, `tests/integration/hints.test.ts`
- **Signatures:** `unlockHint(args: { userId: string; teamId: string; hintId: string }): Promise<{ id: string; contentMd: string; cost: number }>`
- **Behaviour:** FR-HINT-02. `INSERT … ON CONFLICT DO NOTHING`, so the unlock is idempotent. A hint whose challenge is hidden gives 404. Publishes a `hint` event so the scoreboard recomputes.
- **Tests:**
  - `"unlock returns content and deducts cost once"`: unlocking twice deducts the cost only once.
  - `"unlock is per team"`: another team still sees it locked.
  - `"hint of hidden challenge → 404"`
- **Acceptance:** `npx vitest run -c vitest.integration.config.ts tests/integration/hints.test.ts`

---

## M4: Scoreboard & SSE (5 h)

### - [ ] T4.1 Scoreboard service + route
- **Files:** `src/server/services/scoreboard.ts`, `src/app/api/v1/scoreboard/route.ts`, `tests/integration/scoreboard.test.ts`
- **Signatures:** `getScoreboard(limit?: number): Promise<{ version: number; standings: Standing[] }>` · `invalidateScoreboard(): void`
- **Behaviour:** FR-SCORE-01 and FR-SCORE-02. One SQL pass computes the solve counts, then the values are mapped in TS with `challengeValue`. The result is cached in memory until invalidated, and `version` increments on every invalidation. The service subscribes to the bus to invalidate.
- **Tests:**
  - `"score = solves − hint costs"`
  - `"dynamic value applies retroactively"`: team A's score drops after B and C solve.
  - `"tie broken by earlier last solve"`
  - `"hidden teams and admins excluded"`
  - `"first blood counts reported"`
  - `"cache invalidated on solve"`: the version increments.
- **Edge cases:** a team with no solves but a hint unlocked has a negative score and still appears. A team with zero activity is listed with 0.
- **Acceptance:** `npx vitest run -c vitest.integration.config.ts tests/integration/scoreboard.test.ts`

### - [ ] T4.2 SSE stream
- **Files:** `src/app/api/v1/scoreboard/stream/route.ts`, `src/server/services/stream.ts`, `tests/integration/stream.test.ts`
- **Signatures:** `createScoreboardStream(opts: { signal: AbortSignal; ip: string; heartbeatMs?: number; debounceMs?: number }): ReadableStream<Uint8Array>` · `formatSse(event: string, data: unknown): string`
- **Behaviour:** §4.2. The per-IP connection counter is in memory.
- **Tests:**
  - `"formatSse produces event/data/blank line"` (a unit test, it may live in `tests/unit/sse.test.ts`)
  - `"sends initial scoreboard snapshot"`: reads the first chunk and parses it.
  - `"sends solve event after bus publish"`
  - `"debounces snapshots"`: 5 quick publishes give 1 snapshot.
  - `"heartbeat sent"` (with `heartbeatMs: 50`)
  - `"abort unsubscribes"`: the bus listener count returns to its baseline.
  - `"6th stream from same IP → 429"`
- **Acceptance:** `npx vitest run tests/unit/sse.test.ts && npx vitest run -c vitest.integration.config.ts tests/integration/stream.test.ts`

---

## M5: Admin API, YAML import, audit (8 h)

### - [ ] T5.1 Admin challenge CRUD + flag rotation
- **Files:** `src/server/services/admin.ts`, `src/app/api/v1/admin/challenges/route.ts`, `src/app/api/v1/admin/challenges/[id]/route.ts`, `tests/integration/admin-challenges.test.ts`
- **Signatures:** `createChallenge(input: ChallengeInput, actor: Actor): Promise<AdminChallenge>` · `updateChallenge(id, patch: Partial<ChallengeInput>, actor): Promise<AdminChallenge>` · `deleteChallenge(id, actor): Promise<void>` · `listAllChallenges(): Promise<AdminChallenge[]>`
- **Behaviour:** FR-ADMIN-01. A `flag` in the input is HMAC'd and then discarded. `AdminChallenge` never includes `flag_hmac`. Every mutation is audited with `metadata` listing the changed field names (but not the flag value), and a flag rotation is audited as `challenge.flag_rotated`.
- **Tests:**
  - `"player gets 403 on all admin routes"`
  - `"create stores hmac not plaintext"`: the DB row's bytes do not contain the flag.
  - `"rotate flag: old fails, new verifies"`
  - `"audit metadata excludes flag"`
  - `"invalid scoring (min > initial) → 400"`
- **Acceptance:** `npx vitest run -c vitest.integration.config.ts tests/integration/admin-challenges.test.ts`

### - [ ] T5.2 YAML import
- **Files:** `src/server/services/import.ts`, `src/app/api/v1/admin/import/route.ts`, `examples/challenges.yaml` (3 sample challenges with dummy flags), `tests/unit/import-parse.test.ts`, `tests/integration/import.test.ts`
- **Signatures:** `parseImport(text: string): { ok: true; data: ImportFile } | { ok: false; errors: ImportError[] }` · `planImport(data: ImportFile): Promise<ImportReport>` · `applyImport(data: ImportFile, actor: Actor): Promise<ImportReport>` · `ImportReport = { create: string[]; update: string[]; errors: ImportError[] }`
- **Behaviour:** §4.3 and §7. The body is limited to 512 KB (otherwise 413 gives a `VALIDATION_ERROR`). Duplicate slugs within one file are an error.
- **Tests:**
  - `import-parse.test.ts › "parses example file"`: the `examples/challenges.yaml` file is valid.
  - `import-parse.test.ts › "reports path of invalid field"`: a missing `flag` gives `challenges.1.flag`.
  - `import-parse.test.ts › "rejects alias bomb"`: a billion-laughs YAML gives an error and does not hang (the test has a 2 s timeout).
  - `import-parse.test.ts › "rejects duplicate slugs"`
  - `import-parse.test.ts › "rejects non-https attachments"`
  - `import.test.ts › "dry run writes nothing"`
  - `import.test.ts › "apply creates then updates by slug"`
  - `import.test.ts › "apply is all-or-nothing"`: a DB error on the 3rd item leaves 0 rows.
  - `import.test.ts › "audit has counts, no flags"`
- **Acceptance:** `npx vitest run tests/unit/import-parse.test.ts && npx vitest run -c vitest.integration.config.ts tests/integration/import.test.ts`

### - [ ] T5.3 Users, teams, settings, submissions, audit endpoints
- **Files:** `src/app/api/v1/admin/{users/[id],teams/[id],settings,submissions,audit}/route.ts`, the additions to `src/server/services/admin.ts`, `tests/integration/admin-misc.test.ts`
- **Signatures:** `setUserFlags(id, { banned?, role? }, actor)` · `setTeamHidden(id, hidden, actor)` · `updateSettings(input, actor)` · `listSubmissions(filter, cursor?)` · `listAudit(filter, cursor?)`. Pagination is keyset (`created_at, id`) with a page size of 50.
- **Behaviour:** FR-ADMIN-03 through FR-ADMIN-06. Banning revokes all of that user's sessions. Demoting the last admin gives 409. `ctfEnd` must be after `ctfStart`.
- **Tests:**
  - `"ban revokes sessions"`
  - `"cannot demote last admin"`
  - `"settings validation"`
  - `"submissions filter + cursor pagination stable"`
  - `"audit list filter by action"`
- **Acceptance:** `npx vitest run -c vitest.integration.config.ts tests/integration/admin-misc.test.ts`

---

## M6: Player & admin UI (8 h)

### - [ ] T6.1 Shared UI + auth pages
- **Files:** `src/lib/api-client.ts`, `src/components/{Nav,Markdown,FormField,Toast}.tsx`, `src/app/(auth)/login/page.tsx`, `src/app/(auth)/register/page.tsx`, `src/app/team/page.tsx`, `tests/component/markdown.test.tsx`, `tests/unit/api-client.test.ts`
- **Signatures:** `apiFetch<T>(path: string, init?: RequestInit): Promise<T>` (it throws `ApiError { code, message, status, retryAfter? }`) · `<Markdown source: string />`
- **Behaviour:** the server components read the session via a `getCurrentUser()` helper that uses `cookies()`. This helper is the only place `next/headers` is used, in `src/server/http/current-user.ts`. The forms use client components that call the API. The team page offers create and join, and shows the invite code.
- **Tests:**
  - `markdown.test.tsx › "strips raw HTML / script"`: `<img src=x onerror=alert(1)>` produces no `img` element with `onerror`.
  - `markdown.test.tsx › "javascript: links not rendered as href"`
  - `api-client.test.ts › "parses error envelope into ApiError"`
  - `api-client.test.ts › "exposes Retry-After"`
- **Acceptance:** `npx vitest run tests/component/markdown.test.tsx tests/unit/api-client.test.ts && npm run build`

### - [ ] T6.2 Challenge board, detail, scoreboard
- **Files:** `src/app/challenges/page.tsx`, `src/app/challenges/[id]/page.tsx`, `src/components/{ChallengeCard,FlagForm,HintList,ScoreTable,SolveFeed}.tsx`, `src/lib/use-scoreboard-stream.ts`, `src/app/scoreboard/page.tsx`, `src/app/teams/[id]/page.tsx`, `tests/component/flag-form.test.tsx`, `tests/component/score-table.test.tsx`, `tests/unit/use-scoreboard-stream.test.ts`
- **Behaviour:** the board is grouped by category, and solved cards are marked. FlagForm shows the correct, wrong, rate-limited (with a countdown), and first-blood states. Unlocking a hint asks for confirmation with its cost. The scoreboard is live through the hook, which falls back to polling.
- **Tests:**
  - `flag-form.test.tsx › "shows success and first blood"`, `"shows retry countdown on 429"`, `"disables while submitting"`
  - `score-table.test.tsx › "renders ranks and first-blood badge"`
  - `use-scoreboard-stream.test.ts › "updates on scoreboard event"` (a mock EventSource), `"falls back to polling on error"` (fake timers).
- **Acceptance:** `npx vitest run tests/component tests/unit/use-scoreboard-stream.test.ts && npm run build`

### - [ ] T6.3 Admin pages
- **Files:** `src/app/admin/layout.tsx` (a server-side admin guard that redirects players), `src/app/admin/{page,challenges,challenges/[id],import,submissions,users,audit,settings}/page.tsx`, `tests/component/import-report.test.tsx`
- **Behaviour:** CRUD forms, an import page with a YAML textarea or file upload, a "Dry run" step that shows the report, and then "Apply". The tables have filters.
- **Tests:** `import-report.test.tsx › "renders create/update/errors lists"`.
- **Acceptance:** `npx vitest run tests/component/import-report.test.tsx && npm run build`

---

## M7: Security suite & E2E (6 h)

### - [ ] T7.1 OWASP-mapped security tests
- **Files:** `tests/security/{access-control,crypto,injection,xss,bruteforce,first-blood-race,headers,auth,import,audit,csrf}.test.ts(x)`
- **Tests (each file asserts the control in §9.1):**
  - `access-control › "team A cannot unlock hint as team B"`: the server ignores any team id sent by the client.
  - `access-control › "player cannot call any /admin route"`: iterates over every admin route file.
  - `access-control › "hidden challenge not reachable by id or submit"`
  - `crypto › "no plaintext flag or password in any table"`: dumps the tables after the fixtures and searches them.
  - `injection › "SQL metacharacters in username/team/flag are inert"`: `' OR 1=1 --` is stored literally or rejected, and nothing else changes.
  - `xss › "challenge description with script renders inert"`
  - `bruteforce › "IP limit across challenges"`, `"lockout expires"`
  - `first-blood-race › "50 concurrent correct submissions → 1 first blood"`
  - `headers › "CSP, nosniff, frame-ancestors, referrer-policy on HTML and API"`
  - `auth › "session cookie flags"`, `"no user enumeration on login/register timing-insensitive message"`
  - `csrf › "POST without/with foreign Origin rejected on every mutation route"`
  - `audit › "admin actions produce audit rows; audit immutable"`
- **Acceptance:** `npx vitest run -c vitest.integration.config.ts tests/security`
- **Done when:** every row in §9.1 has at least one passing test, and `docs/ARCHITECTURE.md` §9.1 links to the right file names.

### - [ ] T7.2 Playwright E2E
- **Files:** `tests/e2e/{player-flow,admin-import,live-scoreboard}.spec.ts`, `tests/e2e/global-setup.ts` (migrate, reset, create admin, open the event window)
- **Tests:**
  - `player-flow › "register → create team → solve → board shows solved"`
  - `admin-import › "admin dry-runs and applies examples/challenges.yaml"`
  - `live-scoreboard › "solve in context B appears on scoreboard in context A within 3 s without reload"`
- **Acceptance:** `npm run build && npm run test:e2e`

---

## M8: CI & free deploy (4 h)

### - [ ] T8.1 GitHub Actions CI
- **Files:** `.github/workflows/ci.yml`
- **Behaviour:** runs on push and PR to `main`. Jobs: `lint-type-unit` (Node 22, `npm ci`, lint, typecheck, `npm test -- --coverage`), `integration` (`services: postgres:17` with a health check, then `db:migrate`, then `test:int` with the coverage gate), and `e2e` (it needs the jobs above, then `npx playwright install --with-deps chromium`, build, `test:e2e`, and uploads the report on failure). CI secrets are test-only values generated in the job (`openssl rand -base64 32`).
- **Tests:** CI is green on a PR.
- **Acceptance:** push a branch, then `gh run watch` (or check the Actions tab) shows all jobs green.

### - [ ] T8.2 Container + Render/Neon deploy
- **Files:** `Dockerfile` (multi-stage, `output: 'standalone'`, a non-root user, `HEALTHCHECK` on `/api/v1/health`), `.dockerignore`, `render.yaml` (a Blueprint for one free web service with env vars marked `sync: false`), `src/app/api/v1/health/route.ts`, `docs/DEPLOY.md`
- **Behaviour:** the health endpoint returns `200 { ok: true }` after a `select 1`, and never exposes versions or the env. `DEPLOY.md` walks through: create a Neon free project → copy the pooled `DATABASE_URL` → create a Render free web service from the repo → set `DATABASE_URL`, `FLAG_PEPPER` and `APP_ORIGIN` → run the migrate command (`npm run db:migrate` as the pre-deploy step, or once from local) → run `create-admin`. It notes the free-tier limits (15 min spin-down, ~1 min cold start, the Neon storage cap) as checked in ADR 0001, and suggests re-checking them.
- **Tests:** `tests/integration/health.test.ts › "health returns ok and no extra fields"`.
- **Acceptance:** `docker build -t ctf-arena . && docker run --rm -e DATABASE_URL=… -e FLAG_PEPPER=… -e APP_ORIGIN=http://localhost:3000 -p 3000:3000 ctf-arena`, then `curl -s localhost:3000/api/v1/health` gives `{"ok":true}`.

---

## M9: Demo & README screenshots (3 h)

### - [ ] T9.1 Seed data + demo
- **Files:** `scripts/seed.ts`, `examples/demo-challenges.yaml` (8 challenges across web/crypto/forensics/misc/pwn-lite, all with dummy flags), `docs/screenshots/*.png`
- **Behaviour:** `npm run seed` creates 6 demo teams and a randomised solve history so the scoreboard looks alive. It refuses to run when `NODE_ENV=production` unless `--force` is passed.
- **Tests:** `tests/integration/seed.test.ts › "seed is idempotent and refuses in production"`.
- **Acceptance:** `npm run seed && npm run dev`, then capture the screenshots.

### - [ ] T9.2 README update
- **Files:** `README.md`
- **Behaviour:** replace the "planned" markers with the real commands **only for features that work**. Add screenshots (board, challenge with hints, live scoreboard, admin import dry run, audit log), a feature list, the security-controls table linking to `tests/security`, the deploy link, and the CI badge. Change the status line to the honest current state.
- **Done when:** every command in the README has been run on a clean clone and works. No fake output.

---

## Stretch (after the MVP, ~30+ h, each gets its own plan section before starting)
- [ ] S1 (ST-02) Scoreboard freeze, ~3 h
- [ ] S2 (ST-07) Score-over-time chart for the top 10, ~4 h
- [ ] S3 (ST-04) CTFtime JSON export, ~2 h
- [ ] S4 (ST-03) `LISTEN/NOTIFY` event bus (multi-instance), ~4 h. It needs a direct (non-pooled) Neon connection for `LISTEN`.
- [ ] S5 (ST-05) Prerequisite challenges, ~3 h
- [ ] S6 (ST-06) Admin TOTP 2FA, ~5 h
- [ ] S7 (ST-01) Per-team Docker instances on a separate host, ~12 h+. **Read §9.4 first.** It is not $0.
