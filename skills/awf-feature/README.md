# `awf-feature`

Structured, multi-role, human-in-the-loop feature delivery workflow for building new features or evolving existing ones. Works with **any** domain mix (Frontend-only, Backend-only, Full-Stack monorepo, Mobile, Infra, etc.) — not locked to front/back.

## Flow

```mermaid
flowchart TD
    Start(["Idea, spec, or Jira ticket"]) --> Scan["1a. Repo Scan (fast subagent)"]
    Scan --> PM["1b. PM: Scope, Gaps, AC, Domain Briefs (reasoning subagent)"]
    PM --> G1["STOP - Gate 1: Approve scope, gap defaults, and AC"]
    G1 --> Multi{"Multi-domain or architectural choice?"}
    Multi -- Yes --> C["2. Shared Contract and Plan (reasoning subagent)"]
    C --> G2["STOP - Gate 2: Approve contract and ownership"]
    G2 --> Branch["3. Create feat/... branch (inline)"]
    Multi -- No --> Branch
    Branch --> D1["Domain A Agent (balanced)"]
    Branch --> D2["Domain B Agent (balanced)"]
    D1 --> QA["4. QA: Verify every AC item and checks (fresh balanced subagent)"]
    D2 --> QA
    QA --> V{"All checks and AC pass?"}
    V -- "No (max 2 retries)" --> Fix["Send back to owning domain only"] --> QA
    V -- "No (2+ failures)" --> Esc["STOP: Escalate to user"]
    V -- Yes --> G4["STOP - Gate 4: Approve diff, rollout notes, and MR"]
    G4 --> MR["5. Commit, Push, and Create GitLab MR (inline)"]
    MR --> Done(["Return MR URL"])
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). PM scoping and complex contracts escalate to `reasoning`; each domain and QA run on `balanced` subagents (in parallel when file ownership is disjoint); tiny `git`/`glab` commands stay inline.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Scan & PM** | `fast` subagent + `reasoning` subagent | Scans repo conventions (flags, analytics, migrations, tests). PM writes 1 cohesive brief per domain, fills blind spots with recommended defaults, and defines testable `AC-*`. | **Always STOP** |
| **2. Contract & Plan** | `reasoning` subagent (if needed) / inline | Defines shared API contract, flag keys, events, migration, and disjoint file ownership. Skipped for small single-domain tasks. | **STOP** (multi-domain / non-trivial) |
| **3. Branch & Build** | `balanced` subagent per domain (parallel) | Creates `feat/<ticket>-<slug>`. Each domain implements its brief + focused tests. | Conditional (technical blocker only) |
| **4. QA** | Fresh `balanced` subagent | Checks every `AC-*`, runs repo checks + browser UI verification, routes failures *only* to the owning domain. | Escalates after 2 failed retries |
| **5. Review & MR** | Inline (never spawns subagent) | Diff review, AC matrix, rollout notes (flags/migrations/events), Conventional Commit, `glab mr create`. | **Always STOP** before push / MR |

## What the PM Checks for Gaps

Only relevant items are surfaced — each with a **Recommended** default:
- Feature flags / experiments (e.g., GrowthBook) & off-state behavior
- Analytics / tracking events & properties
- DB migrations, backfill, backwards compatibility
- API contracts, error codes, pagination
- Auth & permissions
- UI states (loading, empty, error, validation, RTL/i18n)
- Edge cases, caching, env vars

## Usage

```text
# Run the workflow
Use awf-feature to add saved delivery addresses to checkout (PROJ-210).

# Preview the flow in chat without starting a run
What does awf-feature do?
```
