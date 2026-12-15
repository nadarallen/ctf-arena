# AGENTS.md: guide for coding agents

CTF Arena is a Jeopardy-style CTF platform built as a Next.js (TypeScript) monolith on PostgreSQL. Read this file before making any change.

## Before you start
1. Read the documents in this order:
   - `docs/plans/IMPLEMENTATION_PLAN.md`
   - `docs/ARCHITECTURE.md`
   - `docs/REQUIREMENTS.md`
   - `docs/decisions/`
2. Work **milestone by milestone, task by task, in the order given**. Do not start a task until the previous one is ticked.
3. If the docs conflict with each other, or a task cannot be done as written, stop and write the question under "Open questions" at the bottom of `docs/plans/IMPLEMENTATION_PLAN.md` instead of guessing.

## Rules for every change
- **Write unit tests with every change.** Each task lists named tests and what they assert, so implement exactly those (more is fine).
- **Run the task's acceptance command** before ticking its checkbox, and also run `npm run lint && npm run typecheck`. Never tick a task whose command fails.
- **Keep the checklist current.** Tick the task in `docs/plans/IMPLEMENTATION_PLAN.md`, and update the milestone status table, in the same commit as the work.
- Respect the layering in `docs/ARCHITECTURE.md` §1. Services must not import from `next/*`, and route handlers must hold no business logic.
- Add no new runtime dependency unless an ADR in `docs/decisions/` justifies it.
- Change an API contract (`docs/ARCHITECTURE.md` §5) only by updating the doc first, in the same commit.

## Security rules (non-negotiable)
- **No secrets in the repo.** Config comes from environment variables, validated in `src/server/config/env.ts`. `.env.example` holds placeholders only.
- Never store, log or return plaintext flags, passwords, session tokens or invite codes, except where the contract explicitly returns an invite code to team members.
- Use parameterised queries (Drizzle) only. Never interpolate user input into SQL.
- Render Markdown without raw HTML.
- Every admin mutation writes an audit entry.

## Environment rules
- **Free tiers and open-source dependencies only.** Nothing may require a paid plan or a credit card.
- No personal names, emails, machine-specific or absolute local paths in code, configs or docs.
- Example flags must be obvious dummies (e.g. `CTF{example_...}`).

## Commands
| Purpose | Command |
|---|---|
| Install | `npm ci` |
| Local DB | `docker compose up -d db` |
| Migrate | `npm run db:migrate` |
| Dev server | `npm run dev` |
| Lint / types | `npm run lint && npm run typecheck` |
| Unit + component tests | `npm test` |
| Integration + security tests | `npm run test:int` |
| E2E | `npm run test:e2e` |

(These scripts are created in task T0.1.)

## Commits
- Use Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `chore:`), with one task per commit where practical, referencing the task ID (e.g. `feat(T3.4): flag submission service`).
