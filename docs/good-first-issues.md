# Good first issues

These are intentionally bounded tasks for contributors who are new to the project. Maintainers can
open each item as a GitHub issue using the **Task** template and apply the `good first issue` label.
Before starting, comment on the issue to avoid duplicate work.

## 1. Correct malformed characters in the README

**Area:** documentation  
**Skills:** Markdown  
**Estimate:** small

Replace the visibly malformed encoding sequences in `README.md` (for example, arrows, degree symbols,
and copyright marks) with their intended Unicode characters. Do not rewrite unrelated prose. Verify
that the rendered Markdown table and links remain intact.

**Acceptance criteria:**

- No replacement-character or mojibake sequences remain in `README.md`.
- The real-data and application tables render correctly on GitHub.
- Only documentation files change.

## 2. Add an environment-variable example file

**Area:** backend documentation  
**Skills:** Python configuration, Markdown  
**Estimate:** small

Create `backend/.env.example` from the variables documented in the README. Use safe development
values only; do not include a real API key or database credential. Add one sentence to the README
that explains copying it to `.env`.

**Acceptance criteria:**

- The example contains every currently documented `VDC_*` variable.
- It uses SQLite and localhost-friendly defaults.
- It contains no secret or production credential.

## 3. Add frontend tests for formatting helpers

**Area:** frontend  
**Skills:** TypeScript, Vitest  
**Estimate:** small

Review untested pure functions in `frontend/src/lib/format.ts` and add parameterized Vitest cases for
normal values, boundary values, and missing values. Avoid changing implementation unless a test proves
a defect.

**Acceptance criteria:**

- Tests cover each exported formatter's normal and edge cases.
- `npm test`, `npm run typecheck`, and `npm run build` pass from `frontend/`.
- No browser automation or API calls are added.

## 4. Document the local Docker workflow

**Area:** documentation  
**Skills:** Docker, Markdown  
**Estimate:** small

Extend the README's Docker section with the expected URL, how to stop the stack, and when to use the
Postgres compose file. Confirm each command against the compose files before submitting it.

**Acceptance criteria:**

- Commands match `docker-compose.yml` and `docker-compose.postgres.yml`.
- The instructions do not claim Postgres support is production-tested.
- Existing local-development instructions remain unchanged.
