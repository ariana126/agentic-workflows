---
name: awf-hotfix
description: >-
  Fast, strict, human-in-the-loop production hotfix workflow. Use when there is
  an urgent production incident requiring the smallest possible safe patch off
  the production branch (e.g., main/prod/master). Enforces ultra-minimal edits,
  a clear rollback plan, verification, an urgent GitLab MR via glab, a
  backport/cherry-pick command for develop/staging, and a short team/Slack
  incident update. Also use when the user asks what awf-hotfix does, how it
  works, or wants to preview its flow.
---

# Production Hotfix Workflow (`awf-hotfix`)

A faster, stricter, five-phase workflow for **urgent production incidents** — focused on stopping the bleeding with the **smallest safe patch**, a clear **rollback plan**, an urgent GitLab MR targeting production, and a clean **backport/Slack update** handoff.

*(For non-urgent bugs, use `awf-bug-fix` instead.)*

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without an incident to hotfix):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking what production incident they need to hotfix.

## Core Rules

1. **Language:** Write all responses, branch names, commit messages, MR descriptions, and Slack updates in **English** unless the user explicitly requests another language.
2. **Speed + discipline (ultra-minimal patch):** Only touch the exact lines needed to stop the production incident. **Strictly zero** unrelated refactoring, formatting, renaming, or dependency bumps. Defer deeper structural fixes to a follow-up ticket.
3. **Always branch from production:** Confirm and branch off the actual production branch (e.g., `origin/main`, `origin/prod`, or `origin/master`) — never off `develop` or a feature branch.
4. **Always include a rollback plan:** Before editing, state the exact, fastest safe rollback (e.g., revert commit, disable feature flag, roll back release) — and note if a schema/data change makes rollback non-trivial.
5. **No fabrication & no secrets:** Never guess prod logs or paste tokens/PII into MRs or Slack messages.
6. **Never auto-merge or force-push:** Open the MR only after **Gate 2** approval; never merge or deploy directly.
7. **Respect gates:** Only **2 tight STOP gates** (before editing, and before pushing/opening the MR) so nothing slows down the incident unnecessarily while staying safe.
8. **Retry cap:** If verification fails **twice**, stop and escalate immediately (also evaluate whether rolling back the last release is safer than patching forward).
9. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md). Start on a `balanced` main chat; run broad search/noisy tests on `fast`, use `reasoning` for ambiguous root cause, and **stay inline** for `git` / `glab`.
10. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) for Jira/logs, browser UI verification, and `glab mr create`.
11. **Templates:** Follow the compact templates in [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Rapid Triage & Root Cause
- **Model / execution:** **Spawn `fast` subagent** to search the codebase for the error/symptom and locate recent relevant commits (`git log -n 10 --oneline`); **spawn `reasoning` subagent** if the root cause is ambiguous or risky (skip if obvious single-line regression or main chat is already `reasoning`).
- Confirm:
  - Incident symptom, user impact, and ticket/incident link (if any).
  - **Production base branch** (e.g., `main` / `prod` / `master`) and **backport branch** (e.g., `develop` / `staging`, if the repo uses one).
  - Local `git status` (never discard uncommitted work).
- Check whether **rolling back a recent commit/deploy or toggling a feature flag** is safer and faster than patching forward — if so, say so immediately!
- **GATE 1 (ALWAYS STOP — Confirm Patch & Rollback):** Present the Phase 1 template from [references/templates.md](./references/templates.md):
  - Root cause (`file:line` + confidence)
  - Rollback-vs-patch check (if a recent deploy caused it)
  - Exact ultra-minimal patch proposed + **side effects / blast radius** + risk
  - **Rollback plan**
  - Target prod branch & backport branch
  - Any follow-up cleanup deferred to later
  - Ask the user to confirm before branching and editing.

### Phase 2 — Branch & Minimal Patch
- **Model / execution:** Inline (`balanced`).
- Fetch latest remote and create branch directly off the production base branch (check `git status` first if uncommitted changes exist):
  - `git fetch origin`
  - With ticket ID: `git checkout -b hotfix/<ticket-id>-<short-kebab-slug> origin/<prod-base>`
  - Without ticket ID: `git checkout -b hotfix/<short-kebab-slug> origin/<prod-base>`
- Apply the **smallest safe change** needed to mitigate the incident.
- Add a focused regression test if fast and practical (do not build a massive test harness during an active outage).

### Phase 3 — Targeted Verification
- **Model / execution:** **Spawn `fast` subagent** for large/noisy test, typecheck, or build suites (return pass/fail + key error lines only); stay inline for quick targeted checks or browser UI verification; escalate to `reasoning` if a failure is non-obvious.
- Run the fastest **high-signal** checks that exist in the repo (targeted unit test for the changed area, typecheck, build, and lint if fast).
- For UI incidents, verify with a browser automation tool if available (confirm fix + zero new console/network errors).
- Explicitly state any checks skipped for speed so CI/reviewers know.

### Phase 4 — Pre-Push Gate (Gate 2)
- **Model / execution:** Inline (`balanced`).
- Inspect `git diff` line by line — confirm **zero** stray files, debug logs, or unrelated edits.
- **GATE 2 (ALWAYS STOP before push & MR):** Present the Phase 4 template from [references/templates.md](./references/templates.md):
  - Exact `git diff --stat`, branch (`hotfix/...` → `<prod-base>`), commit message (`fix(<scope>): <short summary> [hotfix]` or `fix(<scope>): <short summary>`)
  - Verification results + skipped checks
  - Side effects & rollback plan
  - Proposed urgent GitLab MR title & description
  - Draft short **Slack / team update**
  - Ready-to-run **backport / cherry-pick reminder** for `<backport-branch>` (e.g. `develop`/`staging`)
  - Ask the user to confirm commit, push, and MR creation.

### Phase 5 — Push, Open Urgent MR & Handoff
- **Model / execution:** **Stay inline** — never spawn a subagent for `git` or `glab`.
- Commit, push (`git push -u origin <branch>`), and open the urgent MR targeting `<prod-base>` via [references/capabilities.md](./references/capabilities.md) (with `--label hotfix` if appropriate/requested).
- Return:
  1. **MR URL** (targeting `<prod-base>`)
  2. **Ready-to-paste Slack / team update**
  3. **Post-merge backport reminder:** exact `git cherry-pick` commands for `<backport-branch>` (if applicable)
  4. **Follow-up reminder:** any deeper structural fix deferred to `awf-task-generator` / `awf-bug-fix`.
