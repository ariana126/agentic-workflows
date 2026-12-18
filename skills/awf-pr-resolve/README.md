# `awf-pr-resolve`

Structured, human-in-the-loop workflow that takes an **unfinished GitLab MR / GitHub PR** (with unresolved review comments, merge conflicts, or failing CI pipelines) and brings it to **merge-ready** state — without blindly agreeing with wrong comments, force-pushing unapproved rebases, or auto-merging.

*(Sibling workflow to `awf-pr-review`.)*

## Flow

```mermaid
flowchart TD
    Start(["MR/PR URL, !ID, or current branch"]) --> P1["1. Inspect MR, Threads, Conflicts, CI, Jira (fast subagent)"]
    P1 --> P2["2. Triage: Fix / Reply / Addressed / Needs Decision (reasoning or inline)"]
    P2 --> G1["STOP - Gate 1: Approve plan and merge vs rebase"]
    G1 --> P3["3. Resolve Conflicts, Apply Fixes, Fix CI (balanced)"]
    P3 --> B{"Ambiguous conflict or contract change?"}
    B -- Yes --> G2["STOP - Gate 2: Resolve blocker with user"] --> P3
    B -- No --> P4["4. Verify Locally and Check Conflict Markers (fast / balanced)"]
    P4 --> V{"Passed?"}
    V -- "No (max 2 retries)" --> P3
    V -- "No (2+ failures)" --> Esc["STOP: Escalate to user"]
    V -- Yes --> G3["STOP - Gate 3: Approve push, replies, and resolves"]
    G3 --> P5["5. Commit, Push, Reply, Resolve Threads (inline)"]
    P5 --> Done(["Return MR URL and pipeline status note"])
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). Fetching noisy CI logs/threads runs on `fast`; tricky triage escalates to `reasoning`; fixes run on `balanced`; `git` and `glab` stay inline.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Inspect** | `fast` subagent + inline | Reads MR, all unresolved threads, `has_conflicts`, latest pipeline + failing job logs, linked Jira ticket, `git fetch`. | — |
| **2. Triage & Plan** | `reasoning` (if complex) / inline | Classifies every thread (`Fix`, `Reply only`, `Already addressed`, `Needs decision`), summarizes conflicts & CI failures with recommended actions. | **ALWAYS STOP** before editing/merging |
| **3. Resolve & Fix** | `balanced` (inline or parallel) | Merges target branch (or rebases if approved), resolves conflicts, applies approved comment & CI fixes. | Conditional (ambiguous conflict / blocker) |
| **4. Verify** | `fast` subagent (noisy suites) / inline | Runs repo checks mirroring CI, verifies zero conflict markers remain. | Escalates after 2 failed retries |
| **5. Push & Reply** | Inline (never spawns subagent) | Commits, pushes, posts replies via `glab`, resolves *only* approved threads (leaves discussions open for reviewer). Never auto-merges. | **ALWAYS STOP** before push / reply |

## Usage

```text
# Bring an MR to merge-ready state
Use awf-pr-resolve on !142

# Preview the flow in chat without starting a run
What does awf-pr-resolve do?
```
