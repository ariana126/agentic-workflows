# Model Tiers (Cost-Aware Routing)

This workflow uses **abstract model tiers** so it stays portable across providers, subscriptions, and host tools.

## Tier Definitions

| Tier | Best For | Avoid Using For |
| :--- | :--- | :--- |
| `fast` | Grepping/searching files, reading tickets, running tests/lint/build, formatting summaries, creating branches/commits, running `glab mr create`, trivial 1–5 line mechanical edits. | Root-cause analysis, architectural trade-offs, subtle concurrency/state bugs. |
| `balanced` | Synthesizing intake context, reproducing bugs, browser UI verification, standard bug fixes, writing focused regression tests, interpreting test failures. | Deep ambiguous debugging after multiple failed attempts. |
| `reasoning` | Tracing complex root causes, evaluating solution options and blast radius/side effects, reviewing risky diffs, breaking out of a failed verification loop. | Formatting MR descriptions, running shell checks, simple file lookups. |

## How to Apply Tiers

### 1. Host supports subagents with per-call model selection
Delegate each phase (or isolated subtask) to a subagent pinned to the mapped model below.

> The table below is illustrative — prefer the closest equivalent available in your active subscription/host.

| Abstract Tier | Claude Code | Antigravity (`invoke_subagent`) | Codex / OpenAI |
| :--- | :--- | :--- | :--- |
| `fast` | Haiku (`haiku`) | `flash_lite` / `flash` | Mini / lightweight reasoning |
| `balanced` | Sonnet (`sonnet`) | `flash` / default (`inherit`) | Standard coding model (medium effort) |
| `reasoning` | Opus (`opus`) | `pro` | Strong reasoning model (high effort) |

### 2. Host runs single-agent (cannot switch models mid-chat)
- Stay in-session and **do not fail or block** because you cannot switch models.
- Keep `fast`-tier steps ultra-brief (no long reasoning dumps for formatting or git commands).
- If the user asks about cost or starts a very heavy bug on a lightweight model (or a trivial typo on a flagship reasoning model), briefly mention the recommended tier.

### 3. Future API Runner
Each phase declares `**Model tier:**` in `SKILL.md` so an external runner (e.g., OpenRouter / LiteLLM) can map `fast` / `balanced` / `reasoning` directly to configured model IDs.
