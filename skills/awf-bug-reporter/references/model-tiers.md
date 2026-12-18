# Model Tiers & Subagent Delegation

This workflow uses **abstract model tiers** (`fast`, `balanced`, `reasoning`) so it stays portable across providers, subscriptions, and host tools.

## Recommended Main-Chat Model

Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code, or your default balanced/medium model in Antigravity).

## Tier & Delegation Table

| Phase / Task | Tier | Execution (when host supports subagents) |
| :--- | :--- | :--- |
| Search symptom in repo, trace callers, check existing tests (Phase 1) | `fast` | **Spawn `fast` subagent** — keep grep/log noise out of main context; return concise `file:line` findings. |
| Browser UI reproduction / intake conversation (Phase 1) | `balanced` (main) | **Stay inline**. |
| Root cause + blast radius / regression analysis — non-trivial (Phase 2) | `reasoning` | **Spawn `reasoning` subagent** (skip if main chat is already `reasoning`). |
| Obvious single-file bug report (Phase 2) | `balanced` (main) | **Stay inline**. |
| Review gate & publish to Jira/GitLab/GitHub (Phase 3–4) | `balanced` (main) | **Stay inline** — never spawn a subagent just for CLI/MCP create calls. |

## Host Model Mapping (Illustrative)

| Abstract Tier | Claude Code (`model`) | Antigravity (`invoke_subagent` `Model`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | `haiku` | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | `sonnet` | `flash` / `inherit` | Standard coding model (medium effort) |
| `reasoning` | `opus` | `pro` | Strong reasoning model (high effort) |

> **Antigravity note:** `invoke_subagent` only accepts the abstract buckets (`inherit`, `flash_lite`, `flash`, `pro`) — not exact model display names.
>
> **Single-agent hosts:** Execute sequentially in-session and **do not fail or block**.
