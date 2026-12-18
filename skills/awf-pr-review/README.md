# `awf-pr-review`

High-signal, human-in-the-loop MR/PR code review workflow. Reads the MR, existing threads, linked Jira ticket, and **actual repository rules** — then reviews from both **product** and **engineering** lenses with zero nitpicks, formats structured comment cards (severity, risk, category, suggested fix), and posts them under **your own account** via `glab` only after your approval.

## Flow

```mermaid
flowchart TD
    Start(["MR/PR URL, !ID, or current branch"]) --> P1["1. Gather MR, Threads, Jira, Repo Rules (fast subagent)"]
    P1 --> G1["STOP - Gate 1: Confirm review focus and default"]
    G1 --> Size{"MR size >= 150 lines?"}
    Size -- Yes --> Prod["2a. Product Reviewer (reasoning subagent)"]
    Size -- Yes --> Eng["2b. Engineering Reviewer (reasoning subagent)"]
    Prod --> Merge["3. Deduplicate, Drop Nitpicks, Format Cards (inline)"]
    Eng --> Merge
    Size -- No --> Single["2. Dual-Lens Reviewer (reasoning subagent)"]
    Single --> Merge
    Merge --> G2["STOP - Gate 2: Approve, edit, or drop comments"]
    G2 --> Post{"glab inline post available?"}
    Post -- Yes --> P4["4. Post inline threads + summary as you (inline)"]
    Post -- No --> Fallback["4. Print copy-paste comments by file:line"]
    P4 --> Done(["Return summary and MR URL"])
    Fallback --> Done
```

## Phases at a Glance

> **Tip:** Start the main chat on a **`balanced`** model (e.g., Sonnet in Claude Code). Fetching noisy diffs runs on `fast`; the actual Product + Engineering review escalates to `reasoning`; posting via `glab` stays inline.

| Phase | Model / Execution | What Happens | Human Gate |
| :--- | :--- | :--- | :--- |
| **1. Gather Context** | `fast` subagent + inline | Reads MR diff/metadata/threads, linked Jira ticket, repo rules (`AGENTS.md`, linters), and `glab auth status`. | **STOP** (confirm focus / strictness) |
| **2. Dual-Lens Review** | 1–2 `reasoning` subagents | Reviews Product (AC, edge cases, flags, analytics) + Engineering (bugs, security, perf, migrations, repo rules). | — |
| **3. Filter & Format** | Inline (`balanced`) | Drops nitpicks & duplicates; formats structured cards with title, severity, risk, category, suggested fix. | **ALWAYS STOP** (pick/edit/drop before posting) |
| **4. Post** | Inline (never spawns subagent) | Posts approved inline discussions + summary via `glab` under your own account (or copy-paste fallback). | — |

## What Each Comment Includes

- **Title** + **Severity badge** (`🔴 Blocker` / `🟠 High` / `🟡 Medium` / `🔵 Low`)
- **Category** (`Product`, `Engineering`, `Repo Rule`, `Security`, `Performance`, `Migration`, `Tests`) & **Risk** (`High` / `Medium` / `Low`)
- **Owner** (`@author` mention)
- **Concise "Why"** (1–3 sentences, citing the repo rule when applicable)
- **Suggested fix** (GitLab `` ```suggestion `` block when exact replacement is safe)

## Usage

```text
# Review a GitLab MR
Use awf-pr-review on !142

# Preview the flow in chat without starting a run
What does awf-pr-review do?
```
