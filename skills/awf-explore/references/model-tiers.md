# Model Tiers & Subagent Delegation

This workflow uses **abstract model tiers** (`fast`, `balanced`, `reasoning`) so it stays portable across providers, subscriptions, and host tools.

## Recommended Main-Chat Model

Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code, or your default balanced/medium model in Antigravity).

## Tier & Delegation Table

| Phase / Task | Tier | Execution (when host supports subagents) |
| :--- | :--- | :--- |
| Directory scan, config discovery, grep for entry points & callers (Phase 1) | `fast` | **Spawn `fast` subagent** — keep noisy listings out of main context; return concise paths. |
| Scope clarification gate (Phase 1) | `balanced` (main) | **Stay inline** (only when scope is huge/ambiguous). |
| Deep synthesis of complex/legacy module (Phase 2) | `reasoning` | **Spawn `reasoning` subagent** (skip if main chat is already `reasoning`). |
| Small/clean module synthesis (Phase 2) | `balanced` (main) | **Stay inline**. |
| Final map, Mermaid diagram & next steps (Phase 3) | `balanced` (main) | **Stay inline**. |

## Host Model Mapping (Illustrative)

| Abstract Tier | Claude Code (`model`) | Antigravity (`invoke_subagent` `Model`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | `haiku` | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | `sonnet` | `flash` / `inherit` | Standard coding model (medium effort) |
| `reasoning` | `opus` | `pro` | Strong reasoning model (high effort) |

> **Antigravity note:** `invoke_subagent` only accepts the abstract buckets (`inherit`, `flash_lite`, `flash`, `pro`) — not exact model display names.
>
> **Single-agent hosts:** Execute sequentially in-session and **do not fail or block**.
