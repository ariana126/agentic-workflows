# Model Tiers & Subagent Delegation

This workflow uses **abstract model tiers** (`fast`, `balanced`, `reasoning`) so it stays portable across providers, subscriptions, and host tools.

## Recommended Main-Chat Model

Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code, or your default balanced/medium model in Antigravity).

## Tier & Delegation Table

| Phase / Task | Tier | Execution (when host supports subagents) |
| :--- | :--- | :--- |
| Fetch MR diff, existing threads, Jira ticket, repo rules (Phase 1) | `fast` | **Spawn `fast` subagent** — keep large diffs/config files out of main context. |
| Focus alignment gate (Phase 1) | `balanced` (main) | **Stay inline**. |
| Deep review — small MR `< ~150` lines (Phase 2) | `reasoning` | **Spawn 1 `reasoning` subagent** covering both lenses (skip if main chat is already `reasoning`). |
| Deep review — medium/large MR (Phase 2) | `reasoning` | **Spawn 2 parallel `reasoning` subagents** (Product Reviewer + Engineering Reviewer). |
| Deduplicate, filter nitpicks, format cards (Phase 3) | `balanced` (main) | **Stay inline**. |
| Post comments via `glab` / update assignee (Phase 4) | `balanced` (main) | **Stay inline** — never spawn a subagent just for `glab` commands. |

## Host Model Mapping (Illustrative)

| Abstract Tier | Claude Code (`model`) | Antigravity (`invoke_subagent` `Model`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | `haiku` | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | `sonnet` | `flash` / `inherit` | Standard coding model (medium effort) |
| `reasoning` | `opus` | `pro` | Strong reasoning model (high effort) |

> **Antigravity note:** `invoke_subagent` only accepts the abstract buckets (`inherit`, `flash_lite`, `flash`, `pro`) — not exact model display names.
>
> **Single-agent hosts:** Execute both lenses sequentially in-session and **do not fail or block**.
