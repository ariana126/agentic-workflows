---
name: awf-pr-resolve
description: >-
  Structured, human-in-the-loop workflow to bring an unfinished GitLab MR or
  GitHub PR to merge-ready state. Use when an MR/PR has unresolved review
  comments, merge conflicts, or failing CI pipelines and the user wants to
  address them, reply/resolve threads, and push updates. Also use when the user
  asks what awf-pr-resolve does, how it works, or wants to preview its flow.
  Triages every unresolved comment (Fix / Reply / Already addressed / Needs
  decision), inspects conflicts and failing pipelines, gets user approval before
  editing and before pushing/replying, and never auto-merges or force-pushes
  without explicit approval.
---

# MR/PR Resolve Workflow (`awf-pr-resolve`)

A portable, five-phase, human-in-the-loop workflow for finishing an open MR/PR — handling **review comments**, **merge conflicts**, and **failing pipelines** cleanly until it is ready to merge.

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without giving an MR/PR to resolve):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking which MR/PR they want to get merge-ready.

## Core Rules

1. **Language:** Write all responses, commit messages, and GitLab thread replies in **English** unless the user explicitly requests another language.
2. **Communication style:** Be concise, structured, and scannable. Always propose a **Recommended** action for every comment, conflict, and pipeline failure.
3. **Do not blindly agree with comments:** Evaluate every reviewer comment critically against the code, repo rules, and linked Jira ticket. If a comment is based on a misunderstanding or a deliberate trade-off, recommend **Reply / Discuss** with clear evidence instead of blindly breaking working code.
4. **Safe git history:**
   - Default to **`git merge origin/<target>`** when resolving conflicts (preserves commit history and GitLab inline comment anchors; avoids force-push). Only `rebase` if the user explicitly prefers it (and then use `--force-with-lease`, never bare `--force`).
   - Check `git status` before switching branches or merging. Never discard uncommitted local changes without asking.
   - **Never merge the MR itself** — stop once it is pushed, replied to, and merge-ready.
5. **Polite thread resolution:** Only mark a thread **resolved** when a fix is pushed (or it was already addressed) **and** the user approves. Leave `Reply / Discuss` threads open for the reviewer to resolve unless the user explicitly says otherwise.
6. **Minimal diff:** Only touch what is needed to resolve the approved comments, conflicts, and CI failures.
7. **No fabrication:** Never guess Jira contents, claim CI passed without checking, or claim a reply/resolution succeeded if `glab` failed.
8. **Respect gates:** Stop and wait for the user at every **STOP** gate marked below.
9. **Retry cap:** If local verification fails **twice** on the same issue, stop looping and escalate to the user with the exact failure output.
10. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md). Start on a `balanced` main chat; offload noisy CI logs / diff / thread fetching to `fast`, escalate complex triage to `reasoning`, implement on `balanced`, and **stay inline** for `git` / `glab`.
11. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) for reading MRs, CI logs, Jira tickets, replying to discussions, and resolving threads (with copy-paste fallback).
12. **Output formatting:** Follow the compact templates in [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Inspect MR, Comments, Conflicts & Pipeline
- **Model / execution:** **Spawn `fast` subagent** to fetch MR metadata, unresolved discussion threads, latest pipeline status + failing job log snippets (root error lines only), and linked Jira ticket; check local `git status` inline.
- Identify the target MR (from URL, `!ID`, or current branch).
- Fetch:
  - MR title, description, source/target branch, `has_conflicts` / `merge_status`, and `glab auth status`.
  - All **unresolved** discussion threads (with `discussion_id`, author, `file:line`, and full thread replies — not just the first note).
  - Latest pipeline status; if failing, inspect the failing job log(s) and extract the exact root error.
  - Linked Jira ticket / spec (if referenced) via [references/capabilities.md](./references/capabilities.md).
- Run `git fetch origin` and check `git status` (do **not** merge/rebase or overwrite local edits yet). If the workspace has uncommitted changes or is on a different branch, note it clearly before proceeding to Phase 3.

### Phase 2 — Triage & Action Plan
- **Model / execution:** **Spawn `reasoning` subagent** when there are complex/disputed review comments, tricky merge conflicts, or non-obvious CI failures (skip if main chat is already `reasoning`); otherwise stay inline (`balanced`).
- Classify **every** unresolved comment thread into one of:
  - **`Fix`** — valid issue; specify exact planned code/test change + draft reply.
  - **`Reply only`** — question, misunderstanding, or intentional trade-off; draft a polite, concise, evidence-backed reply (no code change).
  - **`Already addressed`** — already fixed in a newer commit; cite commit/line + draft reply.
  - **`Needs decision`** — changes scope, contract, or carries a real trade-off; explain briefly with a **Recommended** pick.
- Summarize **merge conflicts** (conflicting files + proposed resolution strategy + `merge` vs `rebase`, defaulting to `merge`).
- Summarize **failing CI jobs** (`Caused by this MR` vs `Likely flaky / unrelated infra` + planned fix or retry note).
- **GATE 1 (ALWAYS STOP before editing, merging, or replying):** Present the Phase 2 triage table from [references/templates.md](./references/templates.md). Ask the user to approve the plan or override any item (e.g., *"approve all except #3 — reply only instead of fixing; use rebase"*).

### Phase 3 — Resolve Conflicts, Apply Fixes & Fix CI
- **Model / execution:** `balanced` — **stay inline** for small, focused changes; **spawn parallel `balanced` subagents** only if fixes span multiple disjoint domains/directories (with disjoint file ownership).
- Ensure the MR's source branch is checked out cleanly (if unrelated uncommitted changes exist, ask the user before switching).
- Execute in order:
  1. **Conflicts (if any):** run `git merge origin/<target>` (or `git rebase origin/<target>` only if explicitly approved). Resolve conflicts carefully without silently dropping either side's intent.
  2. **Approved `Fix` comments:** apply minimal, convention-aligned edits; add/update focused tests when appropriate.
  3. **Approved CI failures:** fix root cause (or note flaky retry if unrelated).
- Check for leftover conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`) across modified files.
- **GATE 2 (Conditional STOP):** Stop *only* if a conflict or fix turns out ambiguous, high-risk, or requires changing the product/API contract.

### Phase 4 — Verify Locally
- **Model / execution:** **Spawn `fast` subagent** for large/noisy test, lint, typecheck, or build suites (return pass/fail + relevant error lines only); stay inline for quick single checks or browser UI verification; escalate to `reasoning` if a failure is non-obvious.
- Run the relevant existing repository checks — prioritizing any check that mirrors a previously failing CI job.
- Confirm zero leftover conflict markers and clean `git diff` (no stray debug logs or unrelated edits).
- For UI-affecting comment fixes, run a quick browser verification if a browser automation tool is available.

### Phase 5 — Confirm, Push, Reply & Resolve Threads
- **Model / execution:** **Stay inline** — never spawn a subagent for `git`, `glab`, or formatting replies.
- **GATE 3 (ALWAYS STOP before push, posting replies, or resolving threads):** Present the Phase 5 summary from [references/templates.md](./references/templates.md):
  - Files changed & conflicts resolved
  - Verification checklist (plus any manual checks left)
  - Proposed commit message(s) (Conventional Commits) and push command (`git push` vs `--force-with-lease` if rebased)
  - **Exact draft reply** for each comment thread + whether it will be marked **`Resolve`** or **`Leave open`**
  - Any `glab` fallback if API access is unavailable
  - Ask the user to confirm!
- After approval:
  1. Commit and push to the MR branch.
  2. Post each approved reply via [references/capabilities.md](./references/capabilities.md) and resolve **only** the approved threads. (If any `glab` call fails, print the ready-to-paste reply grouped by `file:line`.)
  3. Return a crisp summary: pushed commit SHA, replies posted, threads resolved, remaining open threads, MR URL, and note that a new GitLab pipeline is triggered (offer to check `glab ci status` if requested — do **not** merge the MR).
