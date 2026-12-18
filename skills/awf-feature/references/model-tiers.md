# Model Tiers & Subagent Delegation

This workflow uses **abstract model tiers** (`fast`, `balanced`, `reasoning`) so it stays portable across providers, subscriptions, and host tools.

## Recommended Main-Chat Model

Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code, or your default balanced/medium model in Antigravity).

- The main chat acts as the **orchestrator** (talking to you at gates, passing briefs between subagents, running tiny git/glab commands).
- Starting on a flagship `reasoning` model (like Opus) bills every orchestrator turn at the highest tier.
- Starting on `balanced` keeps coordination cheap and escalates **only** Phase 1 PM scoping and Phase 2 complex contracts to `reasoning`.

## Tier & Delegation Table

| Phase / Task | Tier | Execution (when host supports subagents) |
| :--- | :--- | :--- |
| Repo discovery (Phase 1) | `fast` | **Spawn `fast` subagent** — keep directory/grep noise out of main context. |
| PM scoping, gap detection, AC (Phase 1) | `reasoning` | **Spawn `reasoning` subagent** (skip if main chat is already `reasoning`). |
| Shared contract / trade-offs (Phase 2) | `reasoning` | **Spawn `reasoning` subagent** only for multi-domain or non-trivial choices; otherwise inline. |
| Domain implementation (Phase 3) | `balanced` | **Spawn 1 `balanced` subagent per domain** (parallel if file ownership is disjoint). |
| Shared file edit (e.g. shared `types.ts`) | `balanced` | **Inline first** before launching parallel domain subagents, or run domains sequentially. |
| QA verification (Phase 4) | `balanced` | **Spawn 1 fresh `balanced` subagent** (independent from implementers). |
| Large/noisy test or build suite | `fast` | Run via `fast` subagent (or summarize tightly — pass/fail + failing lines only). |
| `git` commands, `glab mr create`, formatting MR, gates (Phase 5) | `balanced` (main) | **Stay inline** — never spawn a subagent just for 1-command git/glab steps. |

## Host Model Mapping (Illustrative)

| Abstract Tier | Claude Code (`model`) | Antigravity (`invoke_subagent` `Model`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | `haiku` | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | `sonnet` | `flash` / `inherit` | Standard coding model (medium effort) |
| `reasoning` | `opus` | `pro` | Strong reasoning model (high effort) |

> **Antigravity note:** `invoke_subagent` only accepts the abstract buckets (`inherit`, `flash_lite`, `flash`, `pro`) — not exact model display names. Antigravity maps each bucket internally.
>
> **Single-agent hosts:** If the host cannot spawn subagents or switch models, execute each role sequentially in-session using [roles.md](./roles.md) and **do not fail or block**.
