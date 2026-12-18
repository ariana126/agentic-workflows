# Bug Investigation & Report Templates

Keep every section sharp and scannable. Omit empty sections instead of writing "N/A". Redact all tokens/secrets/PII.

---

## Phase 1 — Missing Info / Repro Confirmation (Gate 1 — conditional)

```markdown
### Initial Findings
- **Symptom:** <1 line>
- **Likely area:** `<file>:<line>`
- **Repro status:** `<Reproduced | Code-confirmed (needs manual check) | Unverified>`

### Proposed Reproduction Steps
1. <precondition / step 1>
2. <step 2>
- **Expected:** <1 line>
- **Actual:** <1 line>

### Quick Questions
1. **Environment:** <e.g. local / staging / prod, browser?> — *Rec / note:* `<e.g. confirm if on prod>`
2. **Repro check:** Do the steps above reproduce the issue on your side?
3. **Frequency / scope:** <always or intermittent? all users or specific role?>
```

---

## Phase 2 — Full Bug Report Template

```markdown
# [Bug] <Clear, concise title describing the broken behavior>

- **Severity:** `<Critical | High | Medium | Low>` · **Priority:** `<High | Medium | Low>`
- **Repro status:** `<Reproduced | Code-confirmed (needs manual check) | Unverified>`
- **Frequency:** `<Always | Intermittent | Once>`
- **Environment:** `<e.g. prod / staging / local · Chrome 131 · branch/version · feature flag state>`
- **Estimate (suggested):** `<XS | S | M | L>` (`<N>` pts, confidence: `<High | Medium | Low>`)

## Summary
<1–2 crisp sentences describing what is broken and who/what is affected.>

## Preconditions
- <user role, data state, feature flag, or omit if none>

## Steps to Reproduce
1. <step 1>
2. <step 2>
3. <step 3>

## Expected vs. Actual
- **Expected:** <what should happen>
- **Actual:** <what actually happens>

## Evidence *(redacted)*
- **Error / Console / Network:** `<key message or status code>`
- **Screenshot / Log:** <reference or omit if none>

## Suspected Root Cause
- **Location:** `<file>:<line>`
- **Confidence:** `<Confirmed | Hypothesis>`
- **Mechanism:** <2–3 crisp lines explaining why it happens.>

## Blast Radius & Regression Watchpoints
> Check these before and after fixing so other parts of the app do not break.

- **Callers / Shared areas:** `<file>:<line>` — <how it uses the affected code>
- **Naive-fix trap:** <e.g. "Simply returning `0` on null would hide the loading state in `CheckoutSummary`.">
- **Do-not-break behaviors:**
  - <existing behavior 1 that must still work>
  - <existing behavior 2 that must still work>
- **Existing test coverage:** <e.g. `src/cart.test.ts` covers non-empty carts; empty-cart case missing.>

## Suggested Fix Direction *(optional)*
<1–2 lines pointing to a safe direction without over-prescribing.>

## Out of Scope
- <unrelated cleanup/refactor that should not be bundled into this fix>

## Acceptance Criteria (Fix)
- [ ] **AC-1:** <the reported scenario now produces the expected behavior>
- [ ] **AC-2:** <key regression/do-not-break behavior still works>
- [ ] **AC-3:** <regression test added covering the bug>

## Definition of Done
- [ ] Bug no longer reproduces via the steps above
- [ ] All regression watchpoints verified
- [ ] Relevant repo checks pass (`<lint / typecheck / test / build>`)
- [ ] Code reviewed and MR merged cleanly

## Estimate Rationale
<1–2 lines explaining main effort drivers and assumptions.>
```

---

## Phase 3 — Publish Confirmation (Gate 2)

```markdown
### Ready to Publish
- **Available trackers detected:** <e.g. Jira (`twg`), GitLab (`glab`), Copy-paste>
- **Suggested metadata:** Type `Bug`, Priority `<High>`, Labels `<e.g. bug, frontend, checkout>`
- **Workspace:** clean (no files modified)

1. Want to **edit** anything in the report above?
2. Where should I **publish** it? (e.g. `Jira PROJ`, `GitLab`, `GitHub`, or `copy-paste only` — plus optional component/assignee/labels.)
```
