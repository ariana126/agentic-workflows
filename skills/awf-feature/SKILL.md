---
name: awf-feature
description: >-
  Structured, multi-role, human-in-the-loop feature delivery workflow. Use when
  the user asks to build a new feature or modify an existing feature from an
  idea, spec, or Jira ticket. Also use when the user asks what awf-feature does,
  how it works, or wants to preview its flow. Runs a PM phase (scoping, gap
  detection such as analytics/feature flags/migrations, crisp AC, and cohesive
  per-domain briefs), optional shared contract, domain implementation agents
  (e.g., Frontend, Backend, or any domain the repo has), a QA agent verifying
  every AC item with a retry loop, and GitLab MR creation via glab.
---

# Feature Delivery Workflow (`awf-feature`)

A portable, multi-role, five-phase workflow for building new features or evolving existing ones — adaptable to any repo (single-domain, monorepo, or multi-repo) with explicit human checkpoints.

## Explain Mode (Preview Only)

If the user asks **what this workflow does**, **how it works**, or asks to **explain/show its flow** (without giving a feature to build):
- Read [README.md](./README.md) and display its summary, Mermaid flow diagram, and phases/gates table directly in chat.
- Do **not** start Phase 1, run commands, or inspect git/code.
- End with a short one-line prompt asking what feature or ticket they want to run through it.

## Core Rules

1. **Language:** Write all responses, branch names, commit messages, code, and MR descriptions in **English** unless the user explicitly requests another language.
2. **Communication style:** Be concise, structured, and scannable. Short headings, bullets, and compact tables. Always propose a **Recommended** default when asking the user to decide.
3. **Not limited to front/back:** Dynamically detect which domains the feature actually touches (e.g., `Backend`, `Frontend`, `Mobile`, `Data/DB`, `Infra`, `Shared`) based on the request and the repository. Only activate domains that are genuinely needed.
4. **No over-fragmentation:** Produce **one cohesive, complete brief per domain** (not 10 tiny scattered tickets). Split a domain into two tasks only if there is a clear, independent boundary.
5. **Front-load ambiguity in PM:** Fill gaps early (analytics events, feature flags like GrowthBook, migrations, auth, edge cases, UI states) so implementation and QA agents do not spam the user with product questions. Domain agents should only stop for genuine technical blockers in their own domain.
6. **Minimal, convention-aligned code:** Follow existing repository patterns. No unrelated refactors, formatting churn, or unrequested dependency additions.
7. **No fabrication:** Never guess Jira/Figma contents, invent repo conventions, or claim an AC item or UI flow was verified without checking it.
8. **Respect gates:** Stop and wait for the user at every **STOP** gate marked below.
9. **QA retry cap:** If QA fails on the same issue **twice**, stop looping and escalate to the user with the exact failure and recommended path forward.
10. **Cost-aware model tiers & subagents:** Read [references/model-tiers.md](./references/model-tiers.md) and [references/roles.md](./references/roles.md). Start on a `balanced` main chat; delegate per each phase's **Model / execution** rule. Never spawn a subagent just for `git`, `glab`, or formatting.
11. **External capabilities:** Read [references/capabilities.md](./references/capabilities.md) before fetching Jira/Figma/web links, running browser UI checks, or creating a GitLab MR.
12. **Output formatting:** Follow the compact templates in [references/templates.md](./references/templates.md).

---

## Workflow Phases

### Phase 1 — Repo Scan & PM Scoping
- **Model / execution:** `fast` subagent for quick repo discovery (structure, domains, test commands, and whether analytics / feature flags / migrations / i18n exist); **spawn `reasoning` subagent (PM role)** to turn the idea into a spec, spot gaps, and write cohesive domain briefs + AC (skip subagent if main chat is already `reasoning`).
- Fetch any provided Jira ticket, Figma link, or web page using [references/capabilities.md](./references/capabilities.md).
- Inspect `git status` and current branch. Note if this workspace is single-domain, monorepo, or missing a needed repo (mark missing external domains clearly as out-of-workspace dependencies).
- Using the **PM Role & Gap Checklist** in [references/roles.md](./references/roles.md), produce:
  1. **Goal & Scope** (in-scope vs. explicit out-of-scope).
  2. **Open Gaps & Recommendations** — *only* gaps relevant to this feature and repo (e.g., GrowthBook/feature flag key & default, analytics event names, DB migration & rollback, API contract, auth/roles, UI loading/empty/error states). Give every gap a concrete **Recommended** default so the user can approve quickly.
  3. **Domain Workstreams** — 1 complete, self-contained brief per needed domain (what to build/change, constraints, expected behavior).
  4. **Acceptance Criteria (AC)** — numbered, testable items (`AC-1`, `AC-2`, ...).
- **GATE 1 (ALWAYS STOP):** Present the Phase 1 template from [references/templates.md](./references/templates.md). Ask the user to approve the scope, gap defaults, domain split, and AC (or reply with tweaks).

### Phase 2 — Shared Contract & Technical Plan
- **Model / execution:** **Spawn `reasoning` subagent** only when 2+ domains interact or there is a real architectural trade-off; otherwise stay inline (`balanced`).
- *Skip this phase's separate gate* if the feature is small, single-domain, and has one obvious implementation path (proceed straight to Phase 3 after briefly noting the key files).
- When 2+ domains interact (or there are meaningful design choices), define:
  - **Shared Contract:** endpoint paths, request/response shapes, status codes, shared types, feature flag key/type, and analytics event payloads.
  - **Data / Migration plan** (if applicable): schema change, backfill, backwards compatibility.
  - **Key Options & Side Effects** (only if there is a real architectural decision — 1–3 options with a **Recommended** pick).
  - **File ownership boundaries:** disjoint directories/files for each domain agent so parallel work cannot collide.
- **GATE 2 (STOP for multi-domain or non-trivial architectural choices):** Present the Phase 2 template from [references/templates.md](./references/templates.md) and ask the user to approve before creating the branch and writing code.

### Phase 3 — Branch & Domain Implementation
- **Model / execution:** Create branch **inline**. Then **spawn one `balanced` subagent per in-workspace domain** (using the **Domain Engineer Role** in [references/roles.md](./references/roles.md)).
  - Run domain subagents **in parallel** when they have disjoint file ownership and an approved shared contract.
  - If two domains must edit the same file (e.g., a shared `types.ts`), apply the shared contract edit inline first, or run those two domains **sequentially**.
  - On single-agent hosts without subagents, execute one domain cleanly at a time.
- Branch naming (unless user asks to stay on current branch):
  - With ticket ID: `feat/<ticket-id>-<short-kebab-slug>` (e.g., `feat/PROJ-210-saved-addresses`)
  - Without ticket ID: `feat/<short-kebab-slug>`
  - *(If unrelated uncommitted changes exist, ask how to proceed before switching branches.)*
- Pass each domain subagent: its complete PM brief, the shared contract (if any), relevant `AC-*` items, assigned file ownership, and repo conventions.
- Each domain agent implements the minimal change, adds focused tests (where practical), and returns: files touched, checks run, side effects, and any contract deviations.
- **GATE 3 (Conditional STOP):** Stop *only* if a domain agent hits a genuine technical blocker, needs to break the approved contract, or discovers an unexpected high-risk side effect. Present the issue with a **Recommended** resolution.

### Phase 4 — QA Verification (with Loop)
- **Model / execution:** **Spawn a fresh `balanced` subagent (QA role)** from [references/roles.md](./references/roles.md) so verification is independent from the agent(s) that wrote the code. For very large/noisy test or build suites, keep output summarized (pass/fail + relevant error lines only).
- The QA agent checks:
  1. **Every `AC-*` item** (`Pass` / `Fail` / `Manual — pending user check`).
  2. **Automated checks** that actually exist in the repo (tests, typecheck, lint, build — inspect config first; never invent commands).
  3. **Browser UI verification** (when the feature has UI and a browser automation tool is available): walk through happy path + key edge states + check console/network errors.
  4. **Contract & gap compliance:** backend/frontend match the shared contract; agreed analytics events, feature flags, and migrations are wired properly.
  5. **Edge cases & regressions:** quick sanity check on blast radius and side effects.
- **If QA finds failures:**
  - Route each failure *only* back to the owning domain subagent (do not re-run passing domains).
  - After the fix, re-run QA on the affected AC/checks.
  - **Retry cap:** after **2 failed QA loops** on the same issue, **STOP** and escalate to the user with the exact failure report and recommended next step.

### Phase 5 — Review & GitLab MR
- **Model / execution:** **Stay inline** — do *not* spawn a subagent for `git`, `glab`, or formatting the MR.
- Review `git status` and `git diff --stat` (plus any risky hunks) for stray debug logs, unused files, or unintended edits.
- Prepare:
  - Concise change summary grouped by domain
  - `AC-*` verification matrix + automated/manual checks
  - **Side effects & rollout notes** (migrations, feature flags / GrowthBook keys, env vars, analytics events, out-of-workspace dependencies)
  - Proposed commit message(s) (Conventional Commits: `feat(<scope>): <short summary>`)
  - Proposed GitLab MR title & description using [references/templates.md](./references/templates.md)
- **GATE 4 (ALWAYS STOP before push & MR):** Show the Phase 5 summary and ask the user to confirm:
  1. Commit and push the branch?
  2. Create the GitLab MR (ready or draft, and target branch)?
- After approval, commit, push (`git push -u origin <branch>`), and create the MR using [references/capabilities.md](./references/capabilities.md). Return the MR URL cleanly.
