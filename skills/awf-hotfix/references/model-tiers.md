# Model Tiers & Subagent Delegation

This workflow uses **abstract model tiers** (`fast`, `balanced`, `reasoning`) so it stays portable across providers, subscriptions, and host tools.

## Recommended Main-Chat Model

Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code, or your default balanced/medium model in Antigravity). During an incident, speed and accuracy both matter — avoid spawning unnecessary subagents.

## Tier & Delegation Table

| Phase / Task | Tier | Execution (when host supports subagents) |
| :--- | :--- | :--- |
| Search error/symptom & recent git history (Phase 1) | `fast` | **Spawn `fast` subagent** — keep noisy grep/log output out of main context. |
| Ambiguous root cause & patch-vs-rollback check (Phase 1) | `reasoning` | **Spawn `reasoning` subagent** only if root cause is non-obvious (skip if already `reasoning`). |
| Branch & apply minimal patch (Phase 2) | `balanced` (main) | **Stay inline** — fastest and cleanest for a tiny patch. |
| Run targeted/noisy test, typecheck, or build suites (Phase 3) | `fast` | **Spawn `fast` subagent** for large suites (return pass/fail + key error lines only); stay inline for quick checks. |
| `git` commit/push, `glab mr create`, Slack update (Phase 4–5) | `balanced` (main) | **Stay inline** — never spawn a subagent just for `git`/`glab` commands. |

## Host Model Mapping (Illustrative)

| Abstract Tier | Claude Code (`model`) | Antigravity (`invoke_subagent` `Model`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | `haiku` | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | `sonnet` | `flash` / `inherit` | Standard coding model (medium effort) |
| `reasoning` | `opus` | `pro` | Strong reasoning model (high effort) |

> **Antigravity note:** `invoke_subagent` only accepts the abstract buckets (`inherit`, `flash_lite`, `flash`, `pro`) — not exact model display names.
>
> **Single-agent hosts:** Execute sequentially in-session and **do not fail or block**.
