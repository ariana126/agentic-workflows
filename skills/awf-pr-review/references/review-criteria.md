# Review Criteria & Anti-Nitpick Filter

Every proposed comment must pass the **Signal Test** below. If the MR is solid, returning **0 comments** is a great review.

---

## The Signal Test (Mandatory)

Keep a comment **only** if at least one of these is true:
1. It catches a **bug, crash, data corruption, or security vulnerability**.
2. It catches a **product / AC gap** or unintended breaking behavior for users or callers.
3. It catches a **high-risk operational issue** (unsafe migration, missing rollback, missing feature-flag guard, major performance regression, race condition, memory leak).
4. It flags a **missing test** on complex, risky, or core-business logic.
5. It cites an **explicit, documented repository rule** (e.g., in `AGENTS.md`, `CLAUDE.md`, `README.md`, `CONTRIBUTING.md`, or an established architectural boundary) that is violated.

**Automatically DROP:**
- Formatting, semicolons, quotes, import order, or anything already enforced by Prettier/ESLint/linter.
- Subjective naming or "I would have written this with `.reduce()` instead of `for`".
- Praise-only inline comments (put brief positive notes in the top-level summary instead).
- Issues already raised in an existing unresolved MR thread (unless adding critical missed info).
- Asking the author to refactor unrelated code outside the MR's scope.

---

## Lens 1 — Product Reviewer

- **Ticket / AC coverage:** Does the diff satisfy every requirement and AC in the linked Jira ticket or MR description?
- **Missing edge cases & states:** Empty states, loading states, error handling, duplicate submits, boundary values, null/missing fields from backend, RTL/i18n (if used in repo).
- **Feature flags & rollout:** If gated behind a flag (e.g., GrowthBook), is the **off-state** safe and does it preserve existing behavior?
- **Analytics / tracking:** Are expected events fired at the right moment with accurate properties (if applicable)?
- **Scope & UX regressions:** Does this accidentally change behavior for unaffected users, pages, or API consumers?

---

## Lens 2 — Engineering Reviewer

- **Correctness:** Logic bugs, off-by-one, wrong boolean condition, unhandled promise rejections, stale closures, race conditions, mutation of shared state.
- **Security & Auth:** Missing auth/permission checks, IDOR, injection (SQL/XSS/command), exposed secrets/PII in logs or responses, unsafe `dangerouslySetInnerHTML` / `eval`.
- **Data & Migrations:** Destructive schema changes, non-nullable columns without default/backfill, locks on large tables, missing backwards compatibility during rolling deploy.
- **API & Contracts:** Breaking response/request shape changes, mismatched frontend/backend types, wrong HTTP status codes, missing input validation.
- **Performance:** N+1 queries, unbounded loops/fetches, unnecessary re-renders on hot paths, large bundle additions, missing cleanup of listeners/timers.
- **Repository Rules:** Violations of explicit rules in repo docs or conventions established in adjacent files.
- **Tests:** Are critical/risky paths covered? Are tests asserting real behavior rather than mocks of mocks?

---

## Severity & Risk Definitions

| Severity | Badge | Meaning |
| :--- | :--- | :--- |
| `Blocker` | `🔴 Blocker` | Must fix before merge (bug, security hole, data loss, broken contract, missing core AC). |
| `High` | `🟠 High` | Strong risk of regression, edge-case bug, or major repo-rule violation; should fix before merge. |
| `Medium` | `🟡 Medium` | Real improvement or minor edge-case/test gap worth addressing now or via explicit follow-up. |
| `Low` | `🔵 Low` | Small maintainability or non-urgent repo-rule gap (still must pass the Signal Test — not a nitpick). |

| Risk | Meaning |
| :--- | :--- |
| `High` | Could break production users, corrupt data, or leak sensitive info. |
| `Medium` | Could cause partial failure, edge-case bug, or painful rollback. |
| `Low` | Localized impact, easy to spot and revert. |
