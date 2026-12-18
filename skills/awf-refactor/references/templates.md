# Refactor & MR Templates

Keep every section crisp. Omit empty sections instead of writing "N/A".

---

## Phase 2 — Refactor Plan (Gate 1)

```markdown
### Target Snapshot
- **Target:** `<file/or/dir>`
- **Problem:** <1 line — e.g. 400-line component mixing fetching, formatting, and rendering>
- **Callers:** `<N>` callers (`<top paths>`)
- **Test coverage:** `<Strong | Partial | Missing>` (`<test files or "None">`)
- **Git state:** `<branch>` (`<clean | uncommitted changes noted>`)

### Invariants (Must Stay Identical)
- <exported function/component signatures & types>
- <API/DOM/side-effect behavior>

### Plan (Recommended)
1. **Lock behavior:** <characterization test to add first, or "Existing coverage sufficient">
2. **Step 1:** <small, reversible change>
3. **Step 2:** <small, reversible change>
- **Out of scope:** <unrelated files, feature changes, bug fixes>
- **Risk / Blast radius:** `<Low | Medium | High>` — <1-line note>

### Bugs Noticed *(omit if none — intentionally NOT bundled)*
- `<file>:<line>`: <short note> *(recommend tracking separately)*

Approve this refactor plan to proceed?
```

---

## Phase 5 — Pre-Push Review (Gate 2)

```markdown
### Ready for Review
- **Branch:** `refactor/<name>` → target `<base>`
- **Commit:** `refactor(<scope>): <short summary>`

### Changes
- `<file>`: <what moved/simplified>

### Behavior Preservation & Verification
- [x] Public exports, types, and contracts unchanged
- [x] `<command>` — passed
- [ ] Manual sanity check (if any): `<item>`

### Side Effects & Deferred Items
- **Side effects:** <"None — strictly behavior-preserving" or brief watchpoint>
- **Deferred bugs / follow-ups:** <list or omit>

### Proposed MR
**Title:** `refactor(<scope>): <short summary>`

**Description:**
> (include rendered GitLab MR body below)

Confirm to **commit, push, and open the MR** (ready or draft)?
```

---

## GitLab MR Description Template

```markdown
## Summary
Behavior-preserving refactor of `<target>`: <1–2 sentences explaining why and what changed>.

## Behavior & Contract Check
- [x] No intentional external behavior, API, or prop contract changes
- [x] Existing callers unaffected *(or note minimal import path updates)*

## Changes
- <concise bullet>

## Risk & Watchpoints
- **Risk:** `<Low | Medium | High>`
- <watchpoints or "None beyond the scoped files.">

## Verification
- [x] `<test/typecheck/lint/build command>`
- [ ] Manual UI check (if applicable)

## Follow-ups *(omit if none)*
- <noticed bugs or unrelated improvements deferred to separate tickets>
```
