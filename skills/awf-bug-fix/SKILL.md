---
name: awf-bug-fix
description: >-
  Structured, human-in-the-loop bug-fix workflow. Use when the user asks to
  investigate, reproduce, fix, verify, and open a GitLab Merge Request for a
  bug, issue, or Jira ticket. Also use when the user asks what awf-bug-fix does,
  how it works, or wants to preview its flow. Guides the agent from intake and
  reproduction through root-cause analysis, solution options with side effects,
  minimal fix on a fix/ branch, verification (including browser testing when
  available), and GitLab MR creation via glab.
---

# Bug-Fix Workflow (`awf-bug-fix`)

A portable, six-phase workflow for diagnosing and fixing bugs cleanly with explicit human checkpoints.

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without giving a bug to fix):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking if they have a bug or ticket to run through it.

## Core Rules

1. **Language:** Write all responses, branch names, commit messages, code, and MR descriptions in **English** unless the user explicitly requests another language.
2. **Communication style:** Be concise, structured, and scannable. Use short headings, bullets, and compact tables. No filler or narration of routine steps.
3. **Side effects first:** Always call out blast radius, edge cases, and potential regressions when proposing a fix and before pushing.
4. **Minimal diff:** Change only what is needed to fix the bug. No unrelated refactors, formatting churn, or dependency upgrades.
5. **No fabrication:** Never guess Jira ticket contents, claim a bug is reproduced without evidence, or claim a UI was tested if you did not open it.
6. **Respect gates:** Stop and wait for the user at every **STOP** gate marked below.
7. **Retry cap:** If verification fails **twice** after applying a fix, stop looping and escalate to the user with the exact failure output and revised root-cause thoughts.
8. **Cost-aware model tiers:** Each phase specifies an abstract tier (`fast`, `balanced`, `reasoning`). Read [references/model-tiers.md](./references/model-tiers.md) to map tiers when your host supports delegating to subagents with model selection. Never spend a `reasoning` tier subagent on mechanical tasks (running checks, creating branches, formatting MR descriptions). If your host runs single-agent without model switching, execute in-session while still keeping mechanical steps minimal.
9. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) before reading Jira/web links, running browser UI checks, or creating a GitLab MR. Use the best available tool and fall back cleanly.
10. **Output formatting:** Follow the compact templates in [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Intake & Context
- **Model tier:** `fast` (fetch ticket / search files), `balanced` (synthesize).
- If the user provides a Jira ticket, issue URL, or web page, fetch it using the capability fallback chain in [references/capabilities.md](./references/capabilities.md).
- Inspect `git status` and the current branch. Note if there are uncommitted changes before touching anything later.
- Do a quick, targeted search of the repository to locate the relevant area.
- Present a 2–3 line **Summary** (ticket ID if any, expected vs. actual behavior, likely area).
- **GATE 1 (Conditional STOP):** Stop *only* if critical information is missing (e.g., Jira link is behind auth you cannot read, or the symptom is too ambiguous to inspect). Ask at most 3 concrete questions.

### Phase 2 — Reproduce
- **Model tier:** `balanced` (or `fast` if running an existing failing test/command).
- Determine how to reliably reproduce the bug to confirm it exists:
  - Prefer an automated reproduction (existing/minimal unit or integration test, CLI command, or API call).
  - For UI bugs, if a browser automation tool is available, open the app, reproduce the steps, and capture console/network errors and a screenshot.
  - Otherwise, write exact, minimal numbered **Reproduction Steps** for the user.
- **GATE 2 (Conditional STOP):** If you reproduced the bug directly, report the evidence concisely and continue to Phase 3. If you could *not* reproduce it directly (e.g., requires manual UI/auth), **STOP** and ask the user to confirm whether it reproduces before continuing.

### Phase 3 — Root Cause & Options
- **Model tier:** `reasoning`.
- Trace the actual root cause in code. Cite exact file paths, line numbers, and the mechanism that triggers the failure (distinguish confirmed facts from hypotheses).
- Propose **1 to 3 solution options** (do not invent filler options if only one makes sense). For each option, show:
  - Approach (1–2 lines)
  - Pros / Cons
  - **Side effects & blast radius** (other callers, UI states, data/API compatibility, performance)
  - Risk (`low` / `medium` / `high`) and effort (`S` / `M` / `L`)
- Mark one option as **Recommended** with a 1-line rationale.
- **GATE 3 (STOP before editing):** Present the Phase 3 template from [references/templates.md](./references/templates.md) and ask the user to pick an option (or approve the recommended one).
  - *Exception:* If the user explicitly asked you to "just pick the best and fix it", proceed **only** when the recommended option is `low` risk with isolated side effects; otherwise still stop.

### Phase 4 — Branch & Implement
- **Model tier:** `balanced` (or `fast` for trivial, mechanical edits).
- Check the base branch and `git status`. If unrelated uncommitted changes exist, ask how to proceed before switching branches.
- Create and check out a new branch (unless the user asked to stay on the current branch):
  - With ticket ID: `fix/<ticket-id>-<short-kebab-slug>` (e.g., `fix/PROJ-142-empty-cart-total`)
  - Without ticket ID: `fix/<short-kebab-slug>`
- Apply the minimal fix following repository conventions.
- Add or update a focused regression test when the repo has a matching test setup and it is practical.

### Phase 5 — Verify
- **Model tier:** `fast` (run checks), `balanced` (interpret failures / browser verification), escalate to `reasoning` only if a failure is non-obvious.
- Run only the relevant repository checks that actually exist (e.g., targeted tests, typecheck, lint, build). Do not invent commands; inspect `package.json` / project config first.
- For UI bugs, if a browser automation tool is available, re-run the reproduction steps against the running app and confirm the fix plus zero new console/network errors.
- Note clearly what was **not** run or verified (e.g., "No E2E suite in repo" or "Needs manual check in staging").

### Phase 6 — Review & GitLab MR
- **Model tier:** `fast` (summary formatting, git commit/push, `glab mr create`).
- Review your own `git diff` briefly for stray debug logs, unused imports, or unintended changes.
- Prepare:
  - Concise change summary (files touched + why)
  - Verification checklist (automated + any manual checks left for the user)
  - **Side effects / regression watchpoints**
  - Proposed commit message (Conventional Commits: `fix(<scope>): <short summary>`)
  - Proposed GitLab MR title & description using [references/templates.md](./references/templates.md)
- **GATE 4 (STOP before push & MR):** Show the Phase 6 summary and ask the user to confirm:
  1. Commit and push the branch?
  2. Create the GitLab MR (ready or draft, and target branch)?
- After approval, commit, push (`git push -u origin <branch>`), and create the MR using the GitLab flow in [references/capabilities.md](./references/capabilities.md). Return the MR URL cleanly.
