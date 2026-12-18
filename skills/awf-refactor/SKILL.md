---
name: awf-refactor
description: >-
  Safe, behavior-preserving, human-in-the-loop refactoring workflow. Use when
  the user wants to clean up, restructure, decouple, or simplify existing code
  without changing external behavior or contracts. Locks down behavior with
  characterization tests when coverage is weak, splits work into small
  reversible steps on a refactor/ branch, verifies identical behavior and zero
  contract drift, and opens a GitLab MR via glab after approval. Also use when
  the user asks what awf-refactor does, how it works, or wants to preview its
  flow.
---

# Safe Refactor Workflow (`awf-refactor`)

A portable, five-phase, human-in-the-loop workflow for **behavior-preserving refactoring** — locking down existing behavior first, moving in small reversible steps, and keeping external contracts 100% intact.

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without specifying code to refactor):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking which file, module, or pattern they want to refactor.

## Core Rules

1. **Language:** Write all responses, branch names, commit messages, code, and MR descriptions in **English** unless the user explicitly requests another language.
2. **Zero behavior change:** A refactor must preserve external behavior, API/prop contracts, exported types, and observable side effects. If you discover a **bug** while refactoring, **do not silently fix it** inside the refactor — report it so the user can handle it separately via `awf-bug-fix` or `awf-bug-reporter` (unless the user explicitly approves including it).
3. **Tests before edits (when weak):** If the target code lacks test coverage for key paths, add focused **characterization tests** first (asserting current behavior) and confirm they pass *before* restructuring.
4. **Small, reversible steps:** Break the refactor into crisp, incremental steps (and keep the diff strictly scoped — no drive-by cleanups in unrelated files).
5. **No unnecessary abstractions:** Only introduce helpers/modules that genuinely reduce duplication or clarify boundaries. Avoid premature generics or over-engineering.
6. **Respect gates:** Stop and wait for the user at every **STOP** gate marked below.
7. **Retry cap:** If verification fails **twice** after a refactor step, stop and escalate to the user instead of spiraling into rewrites.
8. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md). Start on a `balanced` main chat; scan callers/tests on `fast`, plan complex/cross-file refactors on `reasoning`, execute edits on `balanced`, and **stay inline** for `git` / `glab`.
9. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) for browser UI sanity checks and GitLab MR creation via `glab`.
10. **Templates:** Follow the compact templates in [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Inspect Target, Callers & Test Coverage
- **Model / execution:** **Spawn `fast` subagent** to inspect the target files, all callers/imports/exports, existing tests covering the target, and relevant repo checks (`package.json` scripts, lint, typecheck); check `git status` and current branch inline.
- Assess:
  - What pain point is being solved (duplication, God function/component, tight coupling, tangled conditionals, poor separation)?
  - All external contracts & callers that must stay intact.
  - Current test coverage (`Strong` / `Partial` / `Missing`).
  - Any bugs or edge cases noticed (flag them — do not bundle fixes unapproved).

### Phase 2 — Refactor Plan (Gate 1)
- **Model / execution:** **Spawn `reasoning` subagent** for multi-file, architectural, or tightly coupled refactors (skip if main chat is already `reasoning`); stay inline (`balanced`) for small single-file cleanups.
- Draft a concise plan:
  - **Goal & Invariants** (what stays 100% identical: exports, types, API payloads, UI behavior, side effects).
  - **Characterization tests to add first** (if coverage is `Partial`/`Missing`, and the repo has a test setup).
  - **Ordered incremental steps** (small, reversible).
  - **Out of scope** (unrelated files, bug fixes, feature changes).
  - **Blast radius & risk** (`Low` / `Medium` / `High`) — if there is a real design trade-off, show 2 options with a **Recommended** pick.
- **GATE 1 (ALWAYS STOP before editing):** Present the Phase 2 template from [references/templates.md](./references/templates.md) and ask the user to approve the plan (and whether to include or defer any noticed bug).

### Phase 3 — Branch, Lock Behavior & Refactor
- **Model / execution:** Inline (`balanced`) — keep changes strictly scoped and incremental.
- Check `git status`. If unrelated uncommitted changes exist, ask how to proceed before switching branches.
- Create branch (unless user asked to stay on current branch):
  - With ticket ID: `refactor/<ticket-id>-<short-kebab-slug>`
  - Without ticket ID: `refactor/<short-kebab-slug>`
- Execute in order:
  1. **Characterization tests (if planned):** add focused tests asserting current behavior and confirm they pass *before* modifying production code.
  2. **Incremental refactor:** apply the approved steps cleanly following repository conventions. Update caller imports only if explicitly approved.
  3. **Verify contract preservation:** confirm public exports, types, and behavior match the invariants from Phase 2.

### Phase 4 — Verify Behavior Preservation
- **Model / execution:** **Spawn `fast` subagent** for large/noisy test, typecheck, lint, or build suites (return pass/fail + relevant error lines only); stay inline for quick checks or browser UI sanity checks; escalate to `reasoning` if a failure is non-obvious.
- Run the relevant existing repo checks (tests — including new characterization tests — typecheck, lint, build).
- For UI components, if a browser automation tool is available, do a quick sanity check that the component renders and behaves identically with zero new console/network errors.
- Note any noticed bugs that were intentionally left untouched for a separate ticket.

### Phase 5 — Review & GitLab MR
- **Model / execution:** **Stay inline** — never spawn a subagent for `git`, `glab`, or formatting the MR.
- Review `git diff --stat` and key hunks for stray debug logs, unused imports, or unintended behavioral edits.
- **GATE 2 (ALWAYS STOP before push & MR):** Show the Phase 5 summary (steps completed, files touched, contract-preservation checklist, verification results, side effects/risks, any deferred bugs, commit message `refactor(<scope>): <short summary>`, and GitLab MR preview). Ask the user to confirm:
  1. Commit and push the branch?
  2. Create the GitLab MR (ready or draft, and target branch)?
- After approval, commit, push (`git push -u origin <branch>`), and create the MR via [references/capabilities.md](./references/capabilities.md). Return the MR URL.
