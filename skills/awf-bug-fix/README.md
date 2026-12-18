# `awf-bug-fix`

Structured, six-phase, human-in-the-loop bug-fix workflow. Takes a bug report or Jira ticket from intake and reproduction through root-cause analysis, a minimal fix on a `fix/` branch, verification, and a GitLab Merge Request.

## Flow

```mermaid
flowchart TD
    Start(["Bug report or Jira ticket"]) --> P1["1. Intake and Context (fast / balanced)"]
    P1 --> G1{"Gate 1: Missing critical info?"}
    G1 -- Yes --> Ask1["STOP: Ask up to 3 questions"] --> P1
    G1 -- No --> P2["2. Reproduce (balanced)"]
    P2 --> G2{"Gate 2: Reproduced directly?"}
    G2 -- No --> Ask2["STOP: Ask user to confirm"] --> P3
    G2 -- Yes --> P3["3. Root Cause and Options (reasoning)"]
    P3 --> G3["STOP - Gate 3: Pick option and review side effects"]
    G3 --> P4["4. Branch fix/... and Minimal Edit (balanced)"]
    P4 --> P5["5. Verify: Tests, Checks, Browser UI (fast / balanced)"]
    P5 --> V{"Passed?"}
    V -- "No (max 2 retries)" --> P4
    V -- "No (2+ failures)" --> Esc["STOP: Escalate to user"]
    V -- Yes --> G4["STOP - Gate 4: Approve diff, side effects, and MR"]
    G4 --> P6["6. Commit, Push, and Create GitLab MR (fast)"]
    P6 --> Done(["Return MR URL"])
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). The workflow offloads broad/noisy work to a `fast` subagent, escalates only non-trivial root-cause analysis to a `reasoning` subagent, and keeps tiny commands (`git`, `glab`, gates) inline to avoid subagent overhead.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Intake** | `fast` subagent (broad search) / inline | Reads ticket/URL, checks `git status`, locates code area. | Conditional (if critical info is missing) |
| **2. Reproduce** | inline (`balanced`) | Reproduces via test, command, or browser — or gives manual steps. | Conditional (if not reproduced directly) |
| **3. Root Cause & Options** | `reasoning` subagent (non-trivial) / inline | Cites `file:line`, lists 1–3 options with pros/cons, side effects, risk. | **Always STOP** before editing |
| **4. Branch & Fix** | inline (`balanced`) | Creates `fix/<ticket>-<slug>`, applies minimal edit + regression test. | — |
| **5. Verify** | `fast` subagent (noisy suites) / inline | Runs existing tests/lint/typecheck/build + browser UI re-check. | Escalates after 2 failed retries |
| **6. Review & MR** | inline (never spawns subagent) | Diff review, side effects, Conventional Commit, `glab mr create`. | **Always STOP** before push / MR |

## Capabilities & Fallbacks

- **Jira / Web:** Jira MCP/plugin → Jira CLI → browser session → public fetch → asks you to paste.
- **UI Testing:** Browser automation MCP (Chrome DevTools / Playwright) → numbered manual steps.
- **GitLab MR:** `glab` CLI → GitLab MCP → pushes branch and prints ready-to-paste MR title/body.

## Usage

```text
# Run the workflow
Use awf-bug-fix to investigate and fix PROJ-142: cart total shows NaN when the last item is removed.

# Preview the flow in chat without starting a run
What does awf-bug-fix do?
```
