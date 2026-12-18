# Model Tiers & Subagent Delegation

This workflow uses **abstract model tiers** (`fast`, `balanced`, `reasoning`) so it stays portable across providers, subscriptions, and host tools.

## Recommended Main-Chat Model

Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code, or your default balanced/medium model in Antigravity).

## Tier & Delegation Table

| Phase / Task | Tier | Execution (when host supports subagents) |
| :--- | :--- | :--- |
| Fetch MR, unresolved threads, Jira, failing CI logs (Phase 1) | `fast` | **Spawn `fast` subagent** — keep noisy CI logs and long threads out of main context. |
| Triage comments, conflicts & CI (Phase 2) | `reasoning` / `balanced` | **Spawn `reasoning` subagent** for disputed comments, tricky conflicts, or non-obvious CI failures; stay inline for straightforward MRs. |
| Resolve conflicts & apply fixes (Phase 3) | `balanced` | **Stay inline** for focused changes; **spawn parallel `balanced` subagents** only across disjoint domains/files. |
| Run local tests / lint / build (Phase 4) | `fast` | **Spawn `fast` subagent** for large/noisy suites (return pass/fail + key error lines only); stay inline for quick checks. |
| Escalation on stuck verification failure (Phase 4) | `reasoning` | **Spawn `reasoning` subagent** before retrying. |
| `git` commit/push, `glab` replies & thread resolution, gates (Phase 5) | `balanced` (main) | **Stay inline** — never spawn a subagent just for `git`/`glab` commands. |

## Host Model Mapping (Illustrative)

| Abstract Tier | Claude Code (`model`) | Antigravity (`invoke_subagent` `Model`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | `haiku` | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | `sonnet` | `flash` / `inherit` | Standard coding model (medium effort) |
| `reasoning` | `opus` | `pro` | Strong reasoning model (high effort) |

> **Antigravity note:** `invoke_subagent` only accepts the abstract buckets (`inherit`, `flash_lite`, `flash`, `pro`) — not exact model display names.
>
> **Single-agent hosts:** Execute sequentially in-session and **do not fail or block**.
