# `awf-explore`

Read-only codebase exploration and onboarding workflow. Drop into an unfamiliar repo, package, or legacy feature and get a crisp map: purpose, entry points, data flow (with a Mermaid diagram), conventions, tests, dependencies, and gotchas — without modifying any files.

## Flow

```mermaid
flowchart TD
    Start(["Repo, module, or legacy feature"]) --> P1["1. Scan Tree, Configs, Entry Points (fast subagent)"]
    P1 --> G1{"Gate 1: Huge or ambiguous scope?"}
    G1 -- Yes --> Ask["STOP: Confirm focus area and depth"] --> P2
    G1 -- No --> P2["2. Trace Data Flow, Conventions, Gotchas (reasoning or inline)"]
    P2 --> P3["3. Present Concise Map + Mermaid Diagram (inline)"]
    P3 --> Done(["Suggest drill-down or next workflow"])
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). Broad scanning runs on `fast`; complex legacy synthesis escalates to `reasoning`. Strictly read-only.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Scope & Scan** | `fast` subagent + inline | Maps directory tree, configs, docs, entry points, callers, and tests. | Conditional (only if scope is huge/ambiguous) |
| **2. Trace & Synthesize** | `reasoning` (complex) / inline | Traces entry points → data flow, conventions, boundaries, and gotchas/risks. | — |
| **3. Present Map** | Inline (`balanced`) | Outputs concise report + Mermaid diagram + key files table + next steps. | — |

## Usage

```text
# Explore a module or unfamiliar feature
Use awf-explore on src/features/checkout

# Preview the flow in chat without starting a run
What does awf-explore do?
```
