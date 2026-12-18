# Model Tiers & Subagent Delegation

This workflow uses **abstract model tiers** (`fast`, `balanced`, `reasoning`) so it stays portable across providers, subscriptions, and host tools.

## Recommended Main-Chat Model

Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code, or your default balanced/medium model in Antigravity).

## Tier & Delegation Table

| Phase / Task | Tier | Execution (when host supports subagents) |
| :--- | :--- | :--- |
| Inspect target, callers, exports, existing tests (Phase 1) | `fast` | **Spawn `fast` subagent** — keep grep/listing noise out of main context. |
| Plan multi-file or risky refactor (Phase 2) | `reasoning` | **Spawn `reasoning` subagent** (skip if main chat is already `reasoning`). |
| Plan small single-file cleanup (Phase 2) | `balanced` (main) | **Stay inline**. |
| Add characterization tests & apply refactor (Phase 3) | `balanced` (main) | **Stay inline** — incremental edits are safest in one coherent context. |
| Run noisy test / lint / typecheck / build suites (Phase 4) | `fast` | **Spawn `fast` subagent** (return pass/fail + key error lines only); stay inline for quick checks. |
| `git` commit/push, `glab mr create`, MR formatting (Phase 5) | `balanced` (main) | **Stay inline** — never spawn a subagent just for `git`/`glab` commands. |

## Host Model Mapping (Illustrative)

| Abstract Tier | Claude Code (`model`) | Antigravity (`invoke_subagent` `Model`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | `haiku` | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | `sonnet` | `flash` / `inherit` | Standard coding model (medium effort) |
| `reasoning` | `opus` | `pro` | Strong reasoning model (high effort) |

> **Antigravity note:** `invoke_subagent` only accepts the abstract buckets (`inherit`, `flash_lite`, `flash`, `pro`) — not exact model display names.
>
> **Single-agent hosts:** Execute sequentially in-session and **do not fail or block**.
