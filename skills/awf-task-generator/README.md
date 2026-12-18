# `awf-task-generator`

Collaborative, **read-only**, human-in-the-loop workflow that turns a rough idea into a crisp, engineering-ready ticket — grounded in your actual codebase and docs — and optionally publishes it to **Jira, GitLab Issues, GitHub Issues** (or copy-paste). Its output is designed to feed directly into `awf-feature`.

*(Sibling workflow to `awf-bug-reporter`.)*

## Flow

```mermaid
flowchart TD
    Start(["Idea, topic, or rough spec"]) --> P1["1. Research Codebase, Docs, Conventions (fast subagent)"]
    P1 --> G1["STOP - Gate 1: Discuss 3-5 gaps with recommended defaults"]
    G1 --> More{"Still ambiguous?"}
    More -- "Yes (max 1 round)" --> G1
    More -- No --> P2["2. Draft Full Task: Scope, AC, DoD, Estimate (reasoning or inline)"]
    P2 --> G2["STOP - Gate 2: Review draft and choose tracker"]
    G2 --> Edit{"Edits requested?"}
    Edit -- Yes --> P2
    Edit -- No --> Pub{"Publish or copy-paste?"}
    Pub -- "Jira / GitLab / GitHub" --> P4["4. Create issue via MCP or CLI (inline)"]
    Pub -- "Copy-paste / Fallback" --> Copy["4. Print clean ready-to-paste ticket"]
    P4 --> Done(["Return issue ID and URL"])
    Copy --> Done
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). Codebase/doc scanning runs on `fast`; complex scoping and estimation escalate to `reasoning`; publishing stays inline. Never edits repo files.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Research & Discovery** | `fast` subagent + inline | Scans repo patterns, docs, linked Confluence/Jira/Figma. Checks if task should stay 1 ticket or split. | **STOP** (max 3–5 questions, each with a recommended default) |
| **2. Draft Task** | `reasoning` (if complex) / inline | Writes title, summary, in/out of scope, technical notes (flags, analytics, migrations), `AC-*`, `DoD`, risks, and suggested estimate. | — |
| **3. Review & Target** | Inline (`balanced`) | Shows full rendered ticket + available trackers detected. | **ALWAYS STOP** (approve/edit + pick tracker) |
| **4. Publish** | Inline (never spawns subagent) | Creates issue in Jira, GitLab, GitHub (or other MCP), or outputs copy-paste fallback. | — |

## Usage

```text
# Collaborate on a new task
Use awf-task-generator to spec out saved delivery addresses in checkout.

# Preview the flow in chat without starting a run
What does awf-task-generator do?
```
