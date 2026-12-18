# `awf-bug-reporter`

Collaborative, **read-only**, human-in-the-loop workflow that investigates a bug, documents exact **reproduction steps**, traces the **suspected root cause**, checks **blast radius & regression watchpoints** (so the eventual fix won't break the rest of the app), and optionally publishes the bug ticket to **Jira, GitLab Issues, GitHub Issues** (or copy-paste).

*(Does **not** edit code or fix the bug. Output feeds directly into `awf-bug-fix`. Sibling workflow to `awf-task-generator`.)*

## Flow

```mermaid
flowchart TD
    Start(["Bug symptom, log, or screenshot"]) --> P1a["1a. Search Code, Callers, Tests (fast subagent)"]
    P1a --> P1b["1b. Try Read-Only Repro: Test / Browser (inline)"]
    P1b --> G1{"Gate 1: Missing info or needs manual repro?"}
    G1 -- Yes --> Ask1["STOP: Ask up to 3-5 questions"] --> P2
    G1 -- No --> P2["2. Root Cause, Blast Radius, Draft Report (reasoning or inline)"]
    P2 --> G2["STOP - Gate 2: Review report and choose tracker"]
    G2 --> Edit{"Edits requested?"}
    Edit -- Yes --> P2
    Edit -- No --> Pub{"Publish or copy-paste?"}
    Pub -- "Jira / GitLab / GitHub" --> P4["4. Create Bug issue via MCP or CLI (inline)"]
    Pub -- "Copy-paste / Fallback" --> Copy["4. Print clean ready-to-paste report"]
    P4 --> Done(["Return issue ID and URL"])
    Copy --> Done
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). Repo search and caller tracing run on `fast`; non-trivial root-cause and blast-radius analysis escalates to `reasoning`; publishing stays inline. Never modifies repository files.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Intake & Repro** | `fast` subagent + inline | Locates symptom, traces callers & existing tests, tries read-only repro (test/command/browser). | Conditional (if missing info or manual repro needed) |
| **2. Root Cause & Draft** | `reasoning` (non-trivial) / inline | Traces suspected root cause (`file:line`), checks blast radius / naive-fix traps / do-not-break watchpoints, drafts full report + `AC-*` + `DoD` + estimate. | — |
| **3. Review & Target** | Inline (`balanced`) | Shows full rendered bug report + available trackers detected. | **ALWAYS STOP** (approve/edit + pick tracker) |
| **4. Publish** | Inline (never spawns subagent) | Creates `Bug` issue in Jira, GitLab, GitHub (or other MCP), or outputs copy-paste fallback. | — |

## Usage

```text
# Investigate and report a bug
Use awf-bug-reporter: checkout shows NaN when removing the last cart item on staging.

# Preview the flow in chat without starting a run
What does awf-bug-reporter do?
```
