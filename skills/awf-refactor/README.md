# `awf-refactor`

Safe, **behavior-preserving**, human-in-the-loop refactoring workflow. Inspects callers and test coverage first, locks down current behavior with characterization tests when coverage is weak, restructures in small reversible steps on a `refactor/` branch, verifies zero contract drift, and opens a GitLab MR via `glab`.

*(Intentionally keeps bug fixes separate — if a bug is discovered while refactoring, it is flagged rather than silently mixed in.)*

## Flow

```mermaid
flowchart TD
    Start(["File, module, or pattern to refactor"]) --> P1["1. Inspect Target, Callers, Tests (fast subagent)"]
    P1 --> P2["2. Draft Incremental Plan and Invariants (reasoning or inline)"]
    P2 --> G1["STOP - Gate 1: Approve plan and invariants"]
    G1 --> Cov{"Weak test coverage?"}
    Cov -- Yes --> Test["3a. Add characterization tests and verify green (inline)"]
    Cov -- No --> Branch["3b. Branch refactor/... and apply incremental steps (inline)"]
    Test --> Branch
    Branch --> P4["4. Verify Behavior, Contracts, Checks (fast / balanced)"]
    P4 --> V{"Passed?"}
    V -- "No (max 2 retries)" --> Branch
    V -- "No (2+ failures)" --> Esc["STOP: Escalate to user"]
    V -- Yes --> G2["STOP - Gate 2: Approve diff, checks, and MR"]
    G2 --> P5["5. Commit, Push, and Create GitLab MR (inline)"]
    P5 --> Done(["Return MR URL"])
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). Caller/test inspection runs on `fast`; multi-file planning escalates to `reasoning`; incremental edits stay inline; `git`/`glab` stay inline.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Inspect** | `fast` subagent + inline | Scans target, callers, exports, and existing test coverage (`Strong`/`Partial`/`Missing`). | — |
| **2. Plan** | `reasoning` (multi-file) / inline | Defines invariants, characterization tests (if needed), small reversible steps, blast radius, and flags any noticed bugs. | **ALWAYS STOP** before editing |
| **3. Lock & Refactor** | Inline (`balanced`) | Creates `refactor/<slug>`, adds characterization tests first if needed, applies incremental refactor. | — |
| **4. Verify** | `fast` subagent (noisy suites) / inline | Runs repo checks + confirms exports/contracts unchanged (+ optional browser UI sanity check). | Escalates after 2 failed retries |
| **5. Review & MR** | Inline (never spawns subagent) | Diff review, behavior-preservation check, `refactor(<scope>): ...` commit, `glab mr create`. | **ALWAYS STOP** before push / MR |

## Usage

```text
# Refactor a messy file or module safely
Use awf-refactor on src/features/checkout/CheckoutForm.tsx to separate state logic from rendering.

# Preview the flow in chat without starting a run
What does awf-refactor do?
```
