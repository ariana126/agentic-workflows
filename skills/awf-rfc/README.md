# `awf-rfc`

Collaborative, **read-only by default**, human-in-the-loop workflow for drafting concise **RFCs / technical specs** before breaking big decisions into tasks. Compares 2–3 genuinely viable options grounded in your codebase (pros, cons, side effects, reversibility, migration & rollback plan) and outputs a shareable RFC with a Mermaid diagram.

*(Feeds cleanly into `awf-task-generator` once approved.)*

## Flow

```mermaid
flowchart TD
    Start(["Big technical decision or proposal"]) --> P1["1. Scan Repo, Deps, Existing RFCs (fast subagent)"]
    P1 --> G1["STOP - Gate 1: Align on constraints and candidate options"]
    G1 --> P2["2. Compare Options and Draft RFC (reasoning subagent)"]
    P2 --> G2["STOP - Gate 2: Review RFC and choose output target"]
    G2 --> Edit{"Edits requested?"}
    Edit -- Yes --> P2
    Edit -- No --> Out["4. Save to repo / Publish / Copy-paste (inline)"]
    Out --> Done(["Return file path or URL"])
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). Repo scanning runs on `fast`; options analysis and RFC drafting escalate to `reasoning`; saving/publishing stays inline.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Context & Discovery** | `fast` subagent + inline | Inspects architecture, deps, existing RFCs/ADRs, and linked docs. | **STOP** (confirm constraints & candidate options) |
| **2. Options & Draft** | `reasoning` subagent | Compares 2–3 real options, recommends one, writes design + Mermaid diagram + migration/rollback + high-level task chunks. | — |
| **3. Review & Target** | Inline (`balanced`) | Shows full RFC + available output targets. | **ALWAYS STOP** (approve/edit + pick target) |
| **4. Save / Publish** | Inline (never spawns subagent) | Saves markdown file, publishes to Confluence/Notion/GitLab/GitHub, or outputs copy-paste. | — |

## Usage

```text
# Draft an RFC for an architectural decision
Use awf-rfc: should we migrate our client state from Context to Zustand?

# Preview the flow in chat without starting a run
What does awf-rfc do?
```
