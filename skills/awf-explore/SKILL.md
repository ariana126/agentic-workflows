---
name: awf-explore
description: >-
  Read-only codebase exploration and onboarding workflow. Use when the user
  wants to understand an unfamiliar repository, module, package, or legacy
  feature — mapping its architecture, entry points, data flow (with a Mermaid
  diagram), conventions, tests, dependencies, and gotchas without editing any
  files. Also use when the user asks what awf-explore does, how it works, or
  wants to preview its flow.
---

# Codebase Explore Workflow (`awf-explore`)

A portable, three-phase, **read-only** workflow for quickly understanding an unfamiliar repository, module, or legacy feature — returning a concise map with a Mermaid diagram, conventions, and gotchas.

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without specifying a repo/module/feature to explore):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking which repo, folder, or feature they want to explore.

## Core Rules

1. **Language:** Write all responses in **English** unless the user explicitly requests another language.
2. **Strictly read-only:** Never modify files, create branches, install packages, or run destructive commands.
3. **Concise & evidence-backed:** Cite exact `file:line` or directory paths for every architectural claim. Never dump entire files or long raw listings.
4. **No guessing:** Clearly distinguish **observed in code** from **inferred / unverified** (e.g., runtime-only behavior or external services).
5. **Respect gates:** Only pause at Gate 1 if the scope is huge or ambiguous.
6. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md). Start on a `balanced` main chat; offload broad directory/grep scanning to `fast`, escalate only complex legacy synthesis to `reasoning`.
7. **Templates:** Follow the compact output template in [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Scope & Scan
- **Model / execution:** **Spawn `fast` subagent** to map the directory tree, config files (`package.json`, `tsconfig`, `Dockerfile`, CI, `README.md`, `AGENTS.md`), entry points, callers/dependents, and test files (return concise structured findings — never raw dumps).
- Identify the target scope (whole repo, specific package/folder, or a named feature/flow).
- **GATE 1 (Conditional STOP):** Stop *only* if the request is very broad (e.g., "explain this 500k-line monorepo") and ask which area or depth to prioritize — offering a **Recommended** default (e.g., *"Default: high-level architecture + top-level packages first, then drill into one module."*).

### Phase 2 — Trace Flow & Conventions
- **Model / execution:** **Spawn `reasoning` subagent** for complex, tightly coupled, or legacy modules (skip if main chat is already `reasoning`); stay inline (`balanced`) for small/clean modules.
- Trace:
  1. **Entry points** (routes, pages, CLI bins, API handlers, event listeners, exports).
  2. **End-to-end data/control flow** (from entry point → services/state/hooks → external APIs/DB/storage → output).
  3. **Key conventions & abstractions** (state management, API client, feature flags, analytics, error handling, styling, i18n, tests).
  4. **Boundaries & dependencies** (internal modules imported, external packages/services, who calls this module).
  5. **Gotchas & risks** (implicit coupling, global state, missing tests, magic strings, dead/legacy code, non-obvious side effects).

### Phase 3 — Present Map & Next Steps
- **Model / execution:** Inline (`balanced`).
- Present the structured report using [references/templates.md](./references/templates.md), including a clean **Mermaid diagram** of the core flow/architecture (valid syntax, quoted labels with special characters, no HTML tags).
- End with 2–3 crisp suggested follow-ups (e.g., drill into a specific file, run `awf-task-generator`, `awf-refactor`, or `awf-rfc`).
