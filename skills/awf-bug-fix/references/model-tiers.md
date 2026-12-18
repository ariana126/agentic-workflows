# Model Tiers & Subagent Delegation

This workflow uses **abstract model tiers** (`fast`, `balanced`, `reasoning`) so it stays portable across providers, subscriptions, and host tools.

## Recommended Main-Chat Model

Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code, or your default balanced/medium model in Antigravity).

- Starting on a flagship `reasoning` model (like Opus) bills **every** orchestrator turn, gate conversation, and growing transcript at the highest tier — even if you delegate subtasks to `fast` subagents.
- Starting on `balanced` lets the orchestrator stay cheap and fast, then **escalate only Phase 3** (non-trivial root cause) to a `reasoning` subagent and **offload noisy work** to a `fast` subagent.

## Tier Definitions

| Tier | Best For | Avoid Using For |
| :--- | :--- | :--- |
| `fast` | Broad codebase search, reading long build/test logs, running large test suites, trivial 1–5 line mechanical edits. | Root-cause analysis, architectural trade-offs, subtle concurrency/state bugs. |
| `balanced` | Main-chat orchestration, synthesizing intake context, reproducing bugs, browser UI verification, standard bug fixes, focused regression tests, interpreting failures. | Deep ambiguous debugging after multiple failed attempts. |
| `reasoning` | Tracing complex or cross-file root causes, evaluating solution options and blast radius/side effects, breaking out of a failed verification loop. | Running shell checks, git commands, formatting MR descriptions, simple lookups. |

## When to Spawn a Subagent vs. Stay Inline

Spawning a subagent starts a fresh system prompt and tool schema. For tiny one-command tasks, spawning a subagent is **slower and costs more tokens** than running inline.

| Situation | Action (if host supports model-selectable subagents) |
| :--- | :--- |
| Broad repo search or reading many files (Phase 1) | **Spawn `fast` subagent** (keep noisy output out of main context; return concise file:line findings). |
| Large/noisy test, lint, or build suite (Phase 2 / 5) | **Spawn `fast` subagent** (return only pass/fail status and relevant failing lines). |
| Non-trivial, ambiguous, or multi-file root cause (Phase 3) | **Spawn `reasoning` subagent** (unless the main chat is already on a `reasoning` model). |
| Verification fails unexpectedly / after 1st retry (Phase 5) | **Escalate to `reasoning` subagent** before retrying. |
| Single targeted file read, obvious 1-file bug, standard edit (Phase 4) | **Stay inline** on the main chat. |
| Short 1-command actions (`git status`, `git checkout -b`, `git commit`, `git push`, `glab mr create`), formatting summaries, or talking to the user at gates | **Stay inline** — never spawn a subagent just for these. |

## Host Model Mapping (Illustrative)

When delegating to a subagent, pass the closest model/bucket exposed by your active host:

| Abstract Tier | Claude Code (`model`) | Antigravity (`invoke_subagent` `Model`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | `haiku` | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | `sonnet` | `flash` / `inherit` | Standard coding model (medium effort) |
| `reasoning` | `opus` | `pro` | Strong reasoning model (high effort) |

> **Antigravity note:** `invoke_subagent` only accepts the abstract buckets (`inherit`, `flash_lite`, `flash`, `pro`) — not exact model display names. Antigravity maps each bucket to an underlying model internally.
>
> **Single-agent hosts:** If the host cannot switch models per subagent, execute in-session and **do not fail or block**. Keep mechanical steps brief.
