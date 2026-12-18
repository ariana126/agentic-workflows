# `awf-hotfix`

Fast, strict, human-in-the-loop **production hotfix** workflow. Branches directly off your production branch (`main`/`prod`/`master`), enforces an **ultra-minimal patch** (zero unrelated cleanup), requires a **rollback plan**, opens an urgent GitLab MR via `glab`, and hands you a **backport/cherry-pick command** plus a ready-to-paste **Slack update**.

*(For non-urgent bugs, use `awf-bug-fix` instead.)*

## Flow

```mermaid
flowchart TD
    Start(["Urgent production incident"]) --> P1["1. Rapid Triage, Root Cause, Rollback vs Patch (fast / reasoning)"]
    P1 --> G1["STOP - Gate 1: Confirm minimal patch, rollback plan, and prod base"]
    G1 --> P2["2. Branch hotfix/... off origin/prod and Apply Tiny Patch (inline)"]
    P2 --> P3["3. Targeted Verification: Fast High-Signal Checks (fast / balanced)"]
    P3 --> V{"Passed?"}
    V -- "No (max 2 retries)" --> P2
    V -- "No (2+ failures)" --> Esc["STOP: Escalate or revert last release"]
    V -- Yes --> G2["STOP - Gate 2: Approve diff, urgent MR, and Slack update"]
    G2 --> P5["5. Commit, Push, Open Urgent MR (inline)"]
    P5 --> Done(["Return MR URL, Slack update, and cherry-pick reminder"])
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). Only **2 tight STOP gates** keep incident response fast while protecting production.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Rapid Triage** | `fast` + `reasoning` (if ambiguous) | Finds root cause & recent commits, checks if reverting/flag-toggle is safer than patching, writes rollback plan. | **ALWAYS STOP** before editing |
| **2. Branch & Patch** | Inline (`balanced`) | Branches `hotfix/<slug>` off `origin/<prod-base>`, applies strictly minimal patch (+ fast regression test if practical). | — |
| **3. Verify** | `fast` (noisy suites) / inline | Runs fastest high-signal checks (+ browser UI check if available); lists any skipped checks. | Escalates after 2 failed retries |
| **4. Pre-Push Review** | Inline (`balanced`) | Line-by-line diff check, MR preview, rollback plan, Slack update, cherry-pick command. | **ALWAYS STOP** before push / MR |
| **5. Push & Handoff** | Inline (never spawns subagent) | Commits, pushes, opens urgent MR (`glab mr create --label hotfix`). Never auto-merges. | — |

## Usage

```text
# Hotfix an urgent production issue
Use awf-hotfix: checkout returns 500 in prod after commit abc1234 (base: main, backport: develop).

# Preview the flow in chat without starting a run
What does awf-hotfix do?
```
