---
name: awf-pr-review
description: >-
  High-signal, human-in-the-loop MR/PR code review workflow grounded in
  repository conventions. Use when the user asks to review a GitLab Merge
  Request or GitHub Pull Request (by URL, !ID, or current branch). Also use when
  the user asks what awf-pr-review does, how it works, or wants to preview its
  flow. Reads the MR diff, existing threads, linked Jira ticket, and project
  rules, reviews from both product and engineering lenses (no nitpicks), formats
  structured comments with severity/risk/suggested fixes, asks for user
  approval, and posts inline comments via glab under the user's own account.
---

# MR/PR Review Workflow (`awf-pr-review`)

A portable, four-phase, human-in-the-loop workflow for producing **high-signal, convention-aware** code reviews from both **product** and **engineering** perspectives — never posting anything to GitLab/Git without explicit approval.

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without giving an MR/PR to review):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking which MR/PR they want to review.

## Core Rules

1. **Language:** Write all responses and review comments in **English** unless the user explicitly requests another language.
2. **Communication style:** Be concise, direct, constructive, and scannable. Critique the code, never the author. Always offer a **Recommended** default when asking the user to decide.
3. **Project rules first:** Read the repository's own guidelines (`AGENTS.md`, `CLAUDE.md`, `README.md`, linter/formatter/tsconfig rules, and nearby code) before judging style or patterns. Cite the actual rule when flagging a violation.
4. **Zero nitpicks:** Do **not** comment on formatting/linting already enforced by tools, subjective naming tweaks, or minor stylistic preferences. Only raise issues with **real product, engineering, or maintenance impact** — or explicit repo rule violations.
5. **No duplicates:** Check existing MR discussion threads first. Do not re-post an issue that is already open (only mention if a previous concern is still missed or escalated).
6. **No fabrication:** Never invent Jira ticket contents, guess unseen files, or claim a comment was posted if `glab` failed.
7. **Post as the user, only after approval:** `glab` posts under the **authenticated user's own GitLab account**. Never post comments, change assignees, or approve/request changes before **Gate 2** approval.
8. **Respect gates:** Stop and wait for the user at every **STOP** gate marked below.
9. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md). Start on a `balanced` main chat; offload MR/ticket/repo fetching to `fast`, run deep review on `reasoning`, and **stay inline** for `glab` posting.
10. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) for fetching MRs, reading Jira, and posting inline GitLab discussions (with clean copy-paste fallback).
11. **Comment format & templates:** Follow [references/templates.md](./references/templates.md) strictly so every comment includes title, severity, risk, category, concise explanation, and (when safe) a suggested fix.

---

## Workflow Phases

### Phase 1 — Gather Context & Repo Rules
- **Model / execution:** **Spawn `fast` subagent** to fetch MR metadata/diff/existing threads, linked Jira ticket, and locate repository rules (`AGENTS.md`, `CLAUDE.md`, linter/config, `CONTRIBUTING.md`, adjacent code patterns); synthesize concisely inline.
- Identify the target MR (from URL, `!ID`, or current branch).
- Fetch:
  - MR title, description, author, source/target branch, `diff_refs` (`base_sha`, `start_sha`, `head_sha`), changed files, diff, and existing unresolved/resolved threads.
  - Linked Jira ticket / spec (via [references/capabilities.md](./references/capabilities.md)) if referenced.
  - Repository conventions and linter/typecheck rules relevant to the touched files.
- Verify `glab auth status` (if posting will be used later) so you know which user account will own the comments.
- **GATE 1 (STOP — Focus Alignment):** Present a crisp 3–4 line MR summary (what it does, ticket link if any, size: files/lines, target branch, existing open threads count) and ask the user **what to prioritize** in this review — always offering a **Recommended** default (e.g., *"Default: Product AC + High/Medium engineering risk + repo rules; skip nits. Reply `go` or specify focus areas (e.g. security, perf, migration, UI states)."*).

### Phase 2 — Dual-Lens Review (Product + Engineering)
- **Model / execution:**
  - For **small MRs** (`< ~150` changed lines): **spawn 1 `reasoning` subagent** covering both lenses (skip if main chat is already `reasoning`).
  - For **medium/large MRs**: **spawn 2 parallel `reasoning` subagents** — one **Product Reviewer** and one **Engineering Reviewer** (using [references/review-criteria.md](./references/review-criteria.md)).
- Apply the criteria in [references/review-criteria.md](./references/review-criteria.md):
  - **Product lens:** alignment with Jira/AC/description, missing edge cases, analytics/feature-flag off-state behavior, UX/state gaps (loading/empty/error), unintended scope creep or breaking behavior.
  - **Engineering lens:** correctness, bugs, null/error handling, race conditions, auth/security, performance, data/migration & rollback safety, API/type contract mismatches, missing tests for risky logic, and violations of **documented repository rules**.
- Orchestrator **consolidates and filters**:
  - Remove duplicates across both lenses and against existing MR threads.
  - Drop any nitpick that fails the **"real impact or explicit repo rule"** test.
  - Rank findings: `Blocker` → `High` → `Medium` → `Low`.
  - If the MR is genuinely clean, say so honestly — do **not** invent comments to look thorough.

### Phase 3 — Format & Review Gate
- **Model / execution:** Inline (`balanced`).
- Format every surviving finding using the **Inline Comment Card** in [references/templates.md](./references/templates.md):
  - Title, Severity badge (`Blocker` / `High` / `Medium` / `Low`), Risk (`High` / `Medium` / `Low`), Category, exact `file:line`, concise **Why**, concrete **Suggested fix** (using a GitLab `suggestion` block only when the exact replacement is safe and unambiguous), and optional **Assign / Mention** (default: MR author).
- Pick an overall recommended verdict: `Approve` / `Approve with comments` / `Request changes`.
- **GATE 2 (ALWAYS STOP before posting):** Present:
  1. The numbered **Findings Table** (ID, `file:line`, Severity, Risk, Category, Title).
  2. The full rendered text of each comment.
  3. The proposed top-level summary note, verdict, and optional assignee change.
  4. The GitLab account that will post them (or note that copy-paste fallback will be used).
  - Ask the user which comments to **post, edit, downgrade, or drop**, and whether to post the summary note / update assignee.

### Phase 4 — Post Comments (or Fallback)
- **Model / execution:** **Stay inline** — never spawn a subagent just for `glab` commands.
- Post **only** the approved comments and actions using [references/capabilities.md](./references/capabilities.md):
  - Inline comments as GitLab discussion threads anchored to `diff_refs` (`new_path`/`new_line` or `old_path`/`old_line`).
  - Top-level summary comment (if approved).
  - Assignee update / approval (only if explicitly approved by the user).
- If any inline comment fails to post (e.g., line outside diff, API/auth error, or `glab` unavailable), report the exact reason and print the **ready-to-paste** comment under its `file:line` so the user can paste it manually.
- Return a compact confirmation (posted count, failed/manual count, MR URL).
