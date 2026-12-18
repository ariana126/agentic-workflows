# Response & MR Templates

Keep every section tight. Drop empty sections instead of writing "N/A" everywhere.

---

## Phase 1 + 2 — Intake & Reproduction

```markdown
### Intake
- **Ticket:** <ID or link, if any>
- **Expected:** <1 line>
- **Actual:** <1 line>
- **Area:** `<path/or/module>`
- **Git state:** `<branch>` (<clean | uncommitted changes noted>)

### Reproduction
- **Status:** <Reproduced | Needs manual confirmation | Blocked>
- **Method:** <automated test / command / browser / manual>
1. <step 1>
2. <step 2>
- **Evidence:** <error message, failing test output, console error, or screenshot>
```

---

## Phase 3 — Root Cause & Options (Gate 3)

```markdown
### Root Cause
- **Location:** `<file>:<line>`
- **Why:** <2–3 lines max explaining the exact mechanism>
- **Confidence:** <Confirmed | Hypothesis>

### Options

| Option | Approach | Pros | Cons | Side Effects / Blast Radius | Risk / Effort |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A (Recommended)** | <1 line> | <short> | <short> | <callers, states, edge cases> | Low / S |
| **B** | <1 line> | <short> | <short> | <callers, states, edge cases> | Medium / M |

**Recommendation:** Option A — <1-line reason>.

Which option should I implement?
```

---

## Phase 6 — Pre-Push Review (Gate 4)

```markdown
### Ready for Review
- **Branch:** `fix/<name>` → target `<base>`
- **Commit:** `fix(<scope>): <short summary>`

### Changes
- `<file>`: <what changed and why>

### Verification
- [x] `<command>` — passed
- [ ] Manual check (if needed): <exact thing to verify>

### Side Effects & Watchpoints
- <potential impact or "Isolated to <component/function>; no API or shared-state changes.">

### Proposed MR
**Title:** `fix(<scope>): <short summary>`

**Description:**
> (include rendered GitLab MR body below)

Confirm to **commit, push, and open the MR** (ready or draft)?
```

---

## GitLab MR Description Template

```markdown
## Summary
<1–2 sentences describing what was broken and how it is fixed.>

## Ticket
- <PROJ-123 / link, or remove section if none>

## Root Cause
<1–2 sentences pointing to the underlying cause.>

## Changes
- <concise bullet per meaningful change>

## Side Effects & Risk
- **Risk:** <Low | Medium | High>
- <affected areas, callers, or "None beyond the scoped fix.">

## How to Test
1. <step 1>
2. <step 2>
- **Expected:** <what should happen now>

## Verification
- [x] `<test/typecheck/lint/build command>`
- [ ] Manual UI check (if applicable)
```
