---
name: awf-bug-reporter
description: >-
  Collaborative, read-only, human-in-the-loop bug investigation and reporting
  workflow. Use when the user wants to investigate a suspected bug, build exact
  reproduction steps, inspect suspected root cause and blast radius / regression
  watchpoints (so fixing it will not break the app), and draft a complete bug
  ticket — then optionally publish it to Jira, GitLab Issues, GitHub Issues, or
  another tracker after approval. Does NOT edit code or fix the bug; output is
  designed to feed cleanly into awf-bug-fix. Also use when the user asks what
  awf-bug-reporter does, how it works, or wants to preview its flow.
---

# Bug Reporter Workflow (`awf-bug-reporter`)

A portable, four-phase, **read-only** workflow that investigates a bug with you, documents exact **reproduction steps**, traces the **suspected root cause**, checks **blast radius & regression watchpoints** (so the eventual fix won't break the rest of the app), and optionally publishes a crisp bug report to Jira, GitLab, or GitHub after your approval.

*(Its output is formatted to feed directly into `awf-bug-fix`.)*

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without describing a bug to report):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking which bug or symptom they want to investigate and report.

## Core Rules

1. **Language:** Write all responses and the drafted bug report in **English** unless the user explicitly requests another language.
2. **Read-only on code (do NOT fix it):** Never modify repository files, create branches, or leave stray test files behind. If you reproduce a bug via browser or command, keep the workspace clean. (If the user later wants it fixed, they can pass the ticket to `awf-bug-fix`.)
3. **Verify before claiming:** Clearly distinguish:
   - `Reproduced` (verified via command/test/browser with real evidence)
   - `Code-confirmed (needs manual verification)` (clear bug in code, not executed live)
   - `Unverified / Hypothesis` (needs more info or repro)
4. **Protect the rest of the app (Impact & Regression Check):** Always trace **callers, dependents, shared state, and consumers** of the buggy code so the report includes explicit **Do-Not-Break / Regression Watchpoints** and warns against naive fixes that would cause side effects elsewhere.
5. **Repro-first clarity:** Write exact, minimal, numbered **Reproduction Steps** (including preconditions, user role/state, input data, and **Expected vs. Actual** behavior).
6. **Collaborative & concise:** Ask at most **3–5 focused questions** (only when critical details like environment, role, or input are missing), each with a **Recommended** default or note.
7. **No fabrication & no secrets:** Never invent logs/stack traces, and **redact** real tokens, passwords, cookies, or PII before putting evidence into a ticket.
8. **Respect gates:** Stop and wait for the user at every **STOP** gate. Never create a remote issue without explicit approval.
9. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md). Start on a `balanced` main chat; offload code search and caller tracing to `fast`, use `reasoning` for root-cause and blast-radius analysis on non-trivial bugs, and **stay inline** for publishing.
10. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) for browser UI reproduction, reading logs/docs/Jira, and publishing to Jira, GitLab Issues, GitHub Issues, or other trackers.
11. **Templates:** Follow the compact templates in [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Intake, Reproduction & Code Investigation
- **Model / execution:** **Spawn `fast` subagent** to search the codebase for the symptom/area, locate related files, trace callers/dependents, and check existing tests; attempt live reproduction inline (`balanced`) if a command/test or browser automation tool is available.
- Gather from the user's message (and any linked Jira/Slack/error URL):
  - Symptom (expected vs. actual)
  - Environment (local / staging / prod, browser/OS/app version, feature flag state)
  - Frequency (`always` / `intermittent` / `once`) & affected user scope (all users vs. specific role/data)
  - Error logs, console/network errors, or screenshots (redact any secrets/PII)
- Try to reproduce safely (read-only):
  - Run an existing relevant test/command, **or**
  - For UI bugs, if a browser automation tool (Chrome DevTools / Playwright MCP) is available, open the app, follow the steps, capture console/network errors and a screenshot.
  - Otherwise, draft minimal manual reproduction steps from the code path.
- **GATE 1 (Conditional STOP — Missing Info or Repro Confirmation):** Stop *only* if critical info is missing or you want the user to confirm whether the manual reproduction steps trigger the bug. Ask at most 3–5 focused questions with recommended defaults/notes.

### Phase 2 — Root Cause, Blast Radius & Draft Report
- **Model / execution:** **Spawn `reasoning` subagent** for non-trivial, cross-file, or high-severity bugs (skip if main chat is already `reasoning`); stay inline (`balanced`) for obvious single-file bugs.
- Analyze:
  1. **Suspected Root Cause:** exact `file:line`, mechanism, and confidence (`Confirmed` / `Hypothesis`).
  2. **Blast Radius & Regression Watchpoints ("Don't break the app"):**
     - Other callers/pages/endpoints sharing the buggy code
     - Potential side effects of a naive fix (e.g., breaking another caller's contract, null handling, caching, migration/existing records)
     - Existing behaviors that **must keep working** after the fix
     - Existing test coverage (what is covered vs. missing)
  3. **Optional Fix Direction:** 1–2 concise sentences or a short hint (do *not* write a full implementation — keep the report focused and unbiased).
- Draft the full bug report using [references/templates.md](./references/templates.md):
  - Title, Severity (`Critical`/`High`/`Medium`/`Low`), Priority, Frequency, Environment
  - Summary, Preconditions, **Reproduction Steps**, **Expected vs. Actual**, **Evidence** (redacted)
  - **Suspected Root Cause**, **Blast Radius & Regression Watchpoints**, **Out of Scope**
  - **Acceptance Criteria for the Fix (`AC-*`)**, **Definition of Done (`DoD`)**, **Suggested Estimate**

### Phase 3 — Review & Publish Gate
- **Model / execution:** Inline (`balanced`).
- Check which publishing target(s) are available in the host (Jira MCP/`twg`/`acli`, `glab`, `gh`, Linear/other MCP).
- **GATE 2 (ALWAYS STOP before publishing):** Show the full rendered bug report and ask the user:
  1. Any edits to severity, repro steps, watchpoints, AC, or estimate?
  2. Where should I publish it?
     - **Jira** (project key, issue type `Bug`, optional labels/priority/assignee/component)
     - **GitLab Issues** (optional labels/milestone/assignee)
     - **GitHub Issues** (optional labels/assignee)
     - **Other connected tracker** (if installed)
     - **Copy-paste only** (don't create remotely)

### Phase 4 — Publish (or Copy-Paste Fallback)
- **Model / execution:** **Stay inline** — never spawn a subagent just for CLI/MCP create commands.
- Create the bug ticket **only** on the approved tracker using [references/capabilities.md](./references/capabilities.md).
- Confirm the local repository is clean (no stray edits left behind).
- If publishing fails, report the exact error and output the clean, ready-to-paste report.
- Return the created issue **ID & URL** (and note it can now be handed straight to `awf-bug-fix`).
