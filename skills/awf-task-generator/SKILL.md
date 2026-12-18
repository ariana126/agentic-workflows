---
name: awf-task-generator
description: >-
  Collaborative, human-in-the-loop task and ticket creation workflow. Use when
  the user wants to discuss an idea or requirement, research the codebase and
  docs, and draft a thorough, ready-to-implement ticket (description, scope,
  out of scope, AC, DoD, estimate, technical notes, gaps) — then optionally
  publish it to Jira, GitLab Issues, GitHub Issues, or another tracker after
  approval. Output is designed to feed cleanly into awf-feature. Also use when
  the user asks what awf-task-generator does, how it works, or wants to preview
  its flow.
---

# Task Generator Workflow (`awf-task-generator`)

A portable, four-phase, **read-only** workflow that turns a rough idea into a crisp, engineering-ready task through brief collaboration and real codebase/docs research — then publishes it to Jira, GitLab, GitHub (or copy-paste) only after your approval.

*(Its output is formatted to feed directly into `awf-feature`.)*

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without giving a topic or idea to turn into a task):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking what topic or idea they want to turn into a task.

## Core Rules

1. **Language:** Write all responses and the drafted task in **English** unless the user explicitly requests another language.
2. **Read-only on code:** Do **not** modify repository files, create branches, or make commits. You are creating a specification/ticket, not implementing it.
3. **Collaborative, not an interrogation:** Talk with the user like a sharp PM/tech lead. Keep questions focused (**max 3–5 per round**), grouped cleanly, and give every question a concrete **Recommended** default so the user can approve quickly.
4. **Grounded in real code & docs:** Read the relevant codebase areas, READMEs, existing patterns, and any linked Confluence/Jira/Figma/web docs before drafting. Cite real files/modules — never invent architecture.
5. **Surface blind spots without spam:** Check for analytics events, feature flags (e.g., GrowthBook), DB migrations, auth/permissions, API contracts, UI states (loading/empty/error/RTL/i18n), and dependencies — surface *only* what is relevant to this topic and repo.
6. **Ready for execution:** Every task must include clear **In Scope / Out of Scope**, testable **Acceptance Criteria (`AC-*`)**, **Definition of Done (`DoD`)**, and a **Suggested Estimate** (T-shirt size + optional story points + brief assumptions — clearly marked as an estimate, not a commitment).
7. **No fabrication & no secrets:** Never guess unreadable docs or paste secrets/tokens/PII into a ticket.
8. **Respect gates:** Stop and wait for the user at every **STOP** gate. Never create a Jira/GitLab/GitHub issue without explicit approval.
9. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md). Start on a `balanced` main chat; offload codebase/docs research to `fast`, use `reasoning` for complex scoping/estimation, and **stay inline** for publishing.
10. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) for reading docs/Jira/Figma and publishing to Jira, GitLab Issues, GitHub Issues, or other trackers.
11. **Templates:** Follow the compact templates in [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Research & Discovery
- **Model / execution:** **Spawn `fast` subagent** to scan relevant repository files, conventions (flags, analytics, migrations, tests, docs), and existing related modules (return concise `file:line` findings); fetch any linked Confluence/Jira/Figma/web docs via [references/capabilities.md](./references/capabilities.md); synthesize inline.
- Understand the topic, goal, and whether it creates something new or modifies an existing feature.
- Check if the user's idea overlaps with existing code/features or is actually too big (if it clearly spans multiple independent deliverables, suggest splitting into 2–3 clean tasks instead of one bloated epic — without over-fragmenting!).
- **GATE 1 (STOP — Collaborative Discovery):** Present the Phase 1 template from [references/templates.md](./references/templates.md):
  - 2–3 line understanding + key repo/doc findings
  - Only the relevant **open questions & blind spots** (max 3–5, each with a **Recommended** default)
  - Note if it should be a single task or split
  - *(If critical answers are still ambiguous after the user replies, do at most 1 short follow-up round — otherwise move straight to Phase 2.)*

### Phase 2 — Draft the Task
- **Model / execution:** **Spawn `reasoning` subagent** for complex, cross-domain, or ambiguous tasks (skip if main chat is already `reasoning`); stay inline (`balanced`) for straightforward single-domain tasks.
- Draft the full, structured task using the **Task Ticket Template** in [references/templates.md](./references/templates.md):
  - **Title** (clear, action-oriented)
  - **Type & Priority** (`Task` / `Story` / `Chore` + `High` / `Medium` / `Low`)
  - **Summary & Goal** (why this matters, user/business value)
  - **Context & References** (relevant repo paths/modules, linked docs/tickets/designs)
  - **In Scope** vs. **Out of Scope**
  - **Requirements & Technical Notes** (domain notes — Backend/Frontend/Mobile/Infra/etc. — plus agreed feature flags, analytics events, migrations, API/contract expectations)
  - **Acceptance Criteria (`AC-1`, `AC-2`, ...)** — objective, testable
  - **Definition of Done (`DoD`)** — tailored to the repo's actual checks (tests, lint/typecheck, flag/event wired, migration safe, MR reviewed)
  - **Dependencies, Risks & Side Effects**
  - **Estimate (Suggested)** — T-shirt (`XS`/`S`/`M`/`L`/`XL`) + optional story points + 1–2 line rationale/assumptions + confidence (`High`/`Medium`/`Low`)

### Phase 3 — Review & Publish Gate
- **Model / execution:** Inline (`balanced`).
- Check which publishing target(s) are available in the host (Jira MCP/`twg`/`acli`, `glab`, `gh`, Linear/other MCP) so you can propose the best one accurately.
- **GATE 2 (ALWAYS STOP before publishing):** Show the full rendered task and ask the user:
  1. Are there any edits to the title, scope, AC, DoD, or estimate?
  2. Where should I publish it?
     - **Jira** (specify project key, e.g. `PROJ`, issue type, optional epic/labels/priority/assignee)
     - **GitLab Issues** (optional labels/milestone/assignee)
     - **GitHub Issues** (optional labels/assignee)
     - **Other connected tracker** (if installed)
     - **Copy-paste only** (don't create remotely)
  - *(If the user asks for edits, update the draft and re-confirm quickly before publishing.)*

### Phase 4 — Publish (or Copy-Paste Fallback)
- **Model / execution:** **Stay inline** — never spawn a subagent just for CLI/MCP create commands.
- Create the issue **only** on the approved tracker using [references/capabilities.md](./references/capabilities.md).
- If publishing fails (missing auth, permission, required custom field, or unavailable tool), report the exact error and output the **clean, ready-to-paste** ticket (formatted for Jira or Markdown as requested).
- Return the created issue **ID & URL** (and mention it can now be handed straight to `awf-feature`).
