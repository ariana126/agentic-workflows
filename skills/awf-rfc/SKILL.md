---
name: awf-rfc
description: >-
  Collaborative, human-in-the-loop RFC and technical specification workflow for
  significant architectural or cross-cutting decisions before breaking work into
  tasks. Use when the user wants to evaluate options (pros, cons, side effects,
  migration path, rollback, risks), align on a design, and produce a concise
  RFC ready for Confluence, Notion, GitLab/GitHub, or saving under docs/rfcs/.
  Read-only by default unless the user asks to save the RFC file. Feeds cleanly
  into awf-task-generator. Also use when the user asks what awf-rfc does, how it
  works, or wants to preview its flow.
---

# RFC / Tech Spec Workflow (`awf-rfc`)

A portable, four-phase, **read-only by default** workflow for big technical decisions — comparing 2–3 real options grounded in your codebase, surfacing trade-offs and migration/rollback paths, and producing a shareable RFC before breaking anything into tasks.

*(Its output is designed to feed cleanly into `awf-task-generator`.)*

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without giving a problem or proposal to write an RFC for):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking what technical decision or architecture they want to design.

## Core Rules

1. **Language:** Write all responses and the RFC in **English** unless the user explicitly requests another language.
2. **Read-only by default:** Never edit production code. Only save a markdown file (e.g., `docs/rfcs/...`) or publish externally if the user explicitly approves it at Gate 2.
3. **Real options, no strawmen:** Compare **2–3 genuinely viable options** (including "Do nothing / keep current" when relevant). Never invent fake weak options just to make the favorite look good.
4. **Grounded in real code:** Inspect current architecture, constraints, dependencies, and existing RFCs/ADRs before proposing designs. Cite real files and packages.
5. **Decision-focused & crisp:** Keep the RFC readable by busy engineers and PMs. Lead with context, goals/non-goals, options table, recommended design (with Mermaid diagram), migration/rollout/rollback plan, and risks.
6. **Always recommend:** Give a clear **Recommended** pick with a 1–2 line rationale and explicit trade-offs being accepted.
7. **No fabrication & no secrets:** Never invent benchmarks/metrics you did not measure; never include credentials or PII.
8. **Respect gates:** Stop at every **STOP** gate marked below.
9. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md). Start on a `balanced` main chat; scan repo on `fast`, analyze options & draft RFC on `reasoning`, and **stay inline** for saving/publishing.
10. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) for reading docs and publishing to Confluence, Notion, GitLab/GitHub, a repo markdown file, or copy-paste.
11. **Templates:** Follow [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Context & Discovery
- **Model / execution:** **Spawn `fast` subagent** to inspect existing architecture, relevant packages/configs, callers/consumers, and any existing `docs/rfcs/` or `docs/adr/` conventions; fetch any linked Confluence/Jira/web docs via [references/capabilities.md](./references/capabilities.md); synthesize inline.
- Understand the problem statement, motivation, constraints (timeline, team, backwards compatibility, scale, browser/runtime support), and stakeholders.
- **GATE 1 (STOP — Align on Constraints & Goals):** Present the Phase 1 template from [references/templates.md](./references/templates.md) with:
  - 2–3 line problem summary + key repo findings
  - Max **3–5 crisp constraint/scope questions** (each with a **Recommended** default)
  - Candidate options to compare (ask if the user wants to add/remove any)
  - *(At most 1 short follow-up round if critical constraints remain unclear.)*

### Phase 2 — Options Analysis & Draft RFC
- **Model / execution:** **Spawn `reasoning` subagent** (skip if main chat is already `reasoning`) — RFC trade-offs, migration safety, and blast radius are core reasoning work.
- Draft the RFC using [references/templates.md](./references/templates.md):
  - **Metadata** (Title, Status: `Draft`, Author, Date, Related tickets/links)
  - **Problem & Context** (why now, what happens if we do nothing)
  - **Goals & Non-Goals** (explicitly bound the proposal)
  - **Options Considered** (2–3 viable options: summary, pros, cons, side effects/blast radius, effort, reversibility)
  - **Recommendation & Proposed Design** (clear pick + rationale + compact **Mermaid diagram** of the target architecture/flow + key API/data/contract changes)
  - **Migration, Rollout & Rollback Plan** (phased steps, feature flags like GrowthBook, backwards compatibility, DB migrations, how to roll back safely)
  - **Security, Performance & Operational Impact** (only relevant points)
  - **Risks & Mitigations**
  - **Open Questions** (decisions still needing team input)
  - **Suggested Task Breakdown (High-Level)** — 2–5 logical chunks ready to feed into `awf-task-generator` (do *not* over-fragment)

### Phase 3 — Review & Output Gate
- **Model / execution:** Inline (`balanced`).
- Check available publishing targets (Confluence/`twg`, Notion MCP, `glab`, `gh`, or repo `docs/rfcs/`).
- **GATE 2 (ALWAYS STOP before writing/publishing):** Show the full RFC and ask the user:
  1. Any edits to the options, recommendation, migration plan, or open questions?
  2. Where should I output it?
     - **Save in repo** (e.g., `docs/rfcs/001-<slug>.md` — no commit unless asked)
     - **Confluence** (via MCP / `twg`, specify space/parent page)
     - **GitLab / GitHub Issue** (for team discussion)
     - **Notion** (if MCP connected)
     - **Copy-paste only**

### Phase 4 — Save / Publish (or Copy-Paste Fallback)
- **Model / execution:** **Stay inline** — never spawn a subagent just to write a file or run CLI/MCP create calls.
- Execute **only** the approved output action using [references/capabilities.md](./references/capabilities.md).
- If publishing fails, report the exact error and print the clean copy-paste RFC.
- Return the file path or URL (and mention next step: once approved by the team, hand each high-level chunk to `awf-task-generator`).
