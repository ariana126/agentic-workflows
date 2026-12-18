# RFC Templates

Keep the RFC crisp and decision-oriented. Omit empty sections instead of writing "N/A".

---

## Phase 1 — Discovery & Constraints (Gate 1)

```markdown
### Problem Snapshot
- **Topic:** <1 line>
- **Current state:** <1–2 lines citing real files/packages>
- **Existing RFC/ADR convention:** <e.g. `docs/rfcs/` or "None found">

### Candidate Options to Compare
1. **Option A:** <1 line>
2. **Option B:** <1 line>
3. **Option C (Status quo):** <if relevant>

### Questions & Constraints (with Recommended Defaults)
1. **<Constraint, e.g. Backwards compatibility>:** <question> — *Rec:* `<default>`
2. **<Constraint, e.g. Rollout / timeline>:** <question> — *Rec:* `<default>`
3. **<Constraint, e.g. Non-goal>:** <question> — *Rec:* `<default>`

Reply **`go`** to accept the defaults and options, or share tweaks.
```

---

## Phase 2 — Full RFC Template

````markdown
# RFC: <Clear, concise title>

- **Status:** `Draft`
- **Date:** `<YYYY-MM-DD>`
- **Related:** <tickets, docs, or omit>

## 1. Problem & Context
<2–4 sentences: what is broken/limiting today, why solve it now, and what happens if we do nothing.>

## 2. Goals & Non-Goals
### Goals
- <concrete outcome>

### Non-Goals
- <explicitly out of scope>

## 3. Options Considered

| Option | Summary | Pros | Cons | Side Effects / Blast Radius | Effort / Reversibility |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A (Recommended)** | <1 line> | <short> | <short> | <impact> | M / Easy |
| **B** | <1 line> | <short> | <short> | <impact> | L / Hard |
| **C (Status quo)** | Keep current | Zero work | <cost of waiting> | None | — |

## 4. Recommendation & Proposed Design
**Decision:** Option A — <1–2 line rationale and the main trade-off we accept.>

```mermaid
flowchart LR
    A["Client / Caller"] --> B["New / Updated Component"]
    B --> C["Storage / Service"]
```

### Key Changes
- **Code / Modules:** `<paths>`
- **API / Data / Contracts:** <changes or "None">

## 5. Migration, Rollout & Rollback
- **Migration:** <steps, backwards compatibility, or "No migration needed">
- **Rollout:** <e.g. GrowthBook flag `<key>`, gradual rollout, or direct deploy>
- **Rollback:** <exact safe way to revert if something goes wrong>

## 6. Risks & Mitigations
| Risk | Likelihood / Impact | Mitigation |
| :--- | :--- | :--- |
| <risk> | Medium / High | <mitigation> |

## 7. Open Questions
- [ ] <question still needing team input>

## 8. Suggested High-Level Task Breakdown
*(Ready to hand to `awf-task-generator` once this RFC is approved.)*
1. <chunk 1>
2. <chunk 2>
3. <chunk 3>
````

---

## Phase 3 — Output Confirmation (Gate 2)

```markdown
### Ready to Output
- **Available targets:** <e.g. Save to `docs/rfcs/...`, Confluence (`twg`), GitLab (`glab`), Copy-paste>

1. Any **edits** to the RFC above?
2. Where should I **save or publish** it? (e.g. `save to docs/rfcs/001-<slug>.md`, `Confluence <SPACE>`, `GitLab`, `GitHub`, or `copy-paste only`.)
```
