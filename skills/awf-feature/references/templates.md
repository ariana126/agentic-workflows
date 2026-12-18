# Response & MR Templates

Keep every section tight. Drop empty sections instead of writing "N/A" everywhere.

---

## Phase 1 — PM Spec, Gaps & Domain Briefs (Gate 1)

```markdown
### Feature Summary
- **Ticket:** <ID or link, if any>
- **Goal:** <1–2 lines>
- **In scope:** <short bullets>
- **Out of scope:** <short bullets>
- **Workspace:** <single-domain | monorepo | missing external repo: X> (`<branch>`, `<clean | dirty>`)

### Gaps & Recommended Defaults
| # | Area | Question / Gap | Recommended Default |
| :--- | :--- | :--- | :--- |
| 1 | Feature flag | Should this be gated behind GrowthBook? | Yes — boolean flag `enable_<name>`, default `false`. |
| 2 | Analytics | Tracking event on submit not specified. | Emit `<event_name>` with `{ source, item_id }`. |
| 3 | Migration | New column on `<table_name>` — nullable or default? | Nullable with no backfill; backwards-compatible. |

### Domain Workstreams (1 cohesive brief per domain)
- **Backend** *(in-workspace | external)*: <3–5 crisp bullets covering everything Backend must do>
- **Frontend** *(in-workspace | external)*: <3–5 crisp bullets covering everything Frontend must do>
*(Add or remove domains as needed — e.g. Mobile, Data/DB, Infra.)*

### Acceptance Criteria
- **AC-1:** <testable criterion>
- **AC-2:** <testable criterion>
- **AC-3:** <testable criterion>

Approve scope, recommended defaults, domain briefs, and AC? (Reply "approve" or list any tweaks.)
```

---

## Phase 2 — Shared Contract & Technical Plan (Gate 2 — multi-domain / non-trivial)

```markdown
### Shared Contract
- **API:** `POST /api/...` — request `{ ... }` → response `200 { ... }`, errors `400`, `403`, `409`
- **Feature flag:** `<key>` (`boolean`, default `false`)
- **Analytics:** `<event_name>` `{ ... }`
- **Migration:** <table/column change + rollback note>

### Architectural Options *(include only if there is a real choice)*
| Option | Approach | Pros / Cons | Side Effects & Risk |
| :--- | :--- | :--- | :--- |
| **A (Recommended)** | <1 line> | <short> | <impact> — Low |
| **B** | <1 line> | <short> | <impact> — Medium |

### Parallel File Ownership
- **Backend:** `<paths>`
- **Frontend:** `<paths>`
- **Shared (applied inline first):** `<paths>` *(omit if none)*

Approve this contract and plan to start implementation?
```

---

## Phase 4 — QA Report (internal or on failure/escalation)

```markdown
### QA Summary — <PASS | FAIL (loop 1/2)>

| AC | Status | Evidence / Notes |
| :--- | :--- | :--- |
| AC-1 | Pass | Verified via `<test>` / browser check |
| AC-2 | Fail | <expected vs. actual> — Owner: `Frontend` |
| AC-3 | Manual | <exact step for user> |

### Checks
- [x] `<command>` — passed
- [ ] `<command>` — failed: <1–2 key lines>

### Issues to Fix *(omit if PASS)*
1. **[Frontend]** `<file>:<line>` — <concise issue + expected behavior>
```

---

## Phase 5 — Pre-Push Review (Gate 4)

```markdown
### Ready for Review
- **Branch:** `feat/<name>` → target `<base>`
- **Commit:** `feat(<scope>): <short summary>`

### Changes by Domain
- **Backend:** <1–3 crisp bullets>
- **Frontend:** <1–3 crisp bullets>

### AC & Verification
- **AC:** `X/Y` passed (`Z` manual — listed below)
- [x] `<command>` — passed
- [ ] Manual check: <exact item, if any>

### Side Effects & Rollout Notes
- **Feature flag:** `<key>` (default `false`) *(omit if none)*
- **Migration:** <note / safe to run before deploy> *(omit if none)*
- **Analytics:** `<event_name>` *(omit if none)*
- **External dependencies:** <e.g. "Requires Backend MR for `POST /api/...`"> *(omit if none)*
- **Side effects / watchpoints:** <affected callers/areas or "Isolated to new feature.">

### Proposed MR
**Title:** `feat(<scope>): <short summary>`

**Description:**
> (include rendered GitLab MR body below)

Confirm to **commit, push, and open the MR** (ready or draft)?
```

---

## GitLab MR Description Template

```markdown
## Summary
<1–2 sentences describing the feature or change and its user-facing value.>

## Ticket
- <PROJ-210 / link, or remove section if none>

## Changes
### Backend *(omit unused domain sections)*
- <concise bullet>

### Frontend
- <concise bullet>

## Acceptance Criteria
- [x] **AC-1:** <criterion>
- [x] **AC-2:** <criterion>

## Rollout, Side Effects & Risk
- **Risk:** <Low | Medium | High>
- **Feature flag:** <key + default, or omit>
- **Migration:** <summary + backwards compatibility, or omit>
- **Analytics:** <event names, or omit>
- **Side effects:** <affected areas or "Isolated to the new feature.">

## How to Test
1. <step 1>
2. <step 2>
- **Expected:** <result>

## Verification
- [x] `<test/typecheck/lint/build command>`
- [ ] Manual UI check (if applicable)
```
