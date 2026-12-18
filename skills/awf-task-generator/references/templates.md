# Discovery & Task Templates

Keep every section sharp and scannable. Omit empty sections instead of writing "N/A".

---

## Phase 1 — Discovery & Alignment (Gate 1)

```markdown
### Initial Understanding
- **Topic:** <1 line>
- **Goal:** <1–2 lines>
- **Repo & doc findings:**
  - `<path/or/module>`: <relevant existing code/pattern>
  - Conventions detected: <e.g. GrowthBook flags, analytics helper, Jest tests>
- **Sizing check:** <Fits cleanly as 1 task | Recommend splitting into: A, B>

### Questions & Gaps (with Recommended Defaults)
1. **<Area, e.g. Feature flag>:** <short question> — *Rec:* `<default>`
2. **<Area, e.g. Analytics>:** <short question> — *Rec:* `<default>`
3. **<Area, e.g. Edge case / Scope>:** <short question> — *Rec:* `<default>`

Reply with **`go`** to accept the recommended defaults, or share your tweaks/answers.
```

---

## Phase 2 — Full Task Ticket Template

```markdown
# <Clear, action-oriented title>

- **Type:** `<Story | Task | Chore>` · **Priority:** `<High | Medium | Low>`
- **Domains:** `<e.g. Backend, Frontend>`
- **Estimate (suggested):** `<XS | S | M | L | XL>` (`<N>` pts, confidence: `<High | Medium | Low>`)

## Summary & Goal
<2–3 concise sentences explaining what we are building/changing and why.>

## Context & References
- **Codebase:** `<file/or/dir>` — <why relevant>
- **Docs / Links:** <Confluence, Jira, Figma, or omit>

## Scope
### In Scope
- <concrete item>
- <concrete item>

### Out of Scope
- <explicitly excluded item to prevent scope creep>

## Requirements & Technical Notes
- **<Domain A, e.g. Backend>:** <concise, complete notes>
- **<Domain B, e.g. Frontend>:** <concise, complete notes>
- **API / Contract:** <endpoint/shape or "Uses existing API">
- **Feature flag:** <e.g. GrowthBook key + default `false`, or omit>
- **Analytics:** <event names + key props, or omit>
- **Migration / Data:** <schema change + rollback note, or omit>
- **UI States:** <loading, empty, error, validation, RTL/i18n — if UI>

## Acceptance Criteria
- [ ] **AC-1:** <objective, testable criterion>
- [ ] **AC-2:** <objective, testable criterion>
- [ ] **AC-3:** <objective, testable criterion>

## Definition of Done
- [ ] All acceptance criteria verified (automated tests and/or manual check)
- [ ] Relevant repo checks pass (`<lint / typecheck / test / build>`)
- [ ] Feature flag, analytics events, and migrations verified (if applicable)
- [ ] Code reviewed and MR merged cleanly

## Dependencies, Risks & Side Effects
- **Dependencies:** <other tickets/teams/APIs, or "None">
- **Risks / Side effects:** <blast radius or "Isolated to new feature">

## Estimate Rationale
<1–2 lines explaining main effort drivers and assumptions.>
```

---

## Phase 3 — Publish Confirmation (Gate 2)

```markdown
### Ready to Publish
- **Available trackers detected:** <e.g. Jira (`twg`), GitLab (`glab`), Copy-paste>
- **Suggested metadata:** Type `<Task>`, Priority `<Medium>`, Labels `<e.g. frontend, checkout>`

1. Want to **edit** anything in the ticket above?
2. Where should I **publish** it? (e.g. `Jira PROJ`, `GitLab`, `GitHub`, or `copy-paste only` — plus optional epic/assignee/labels.)
```
