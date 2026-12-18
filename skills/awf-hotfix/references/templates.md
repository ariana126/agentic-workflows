# Hotfix, MR & Slack Templates

Keep every section ultra-crisp for rapid incident response. Redact all secrets/PII.

---

## Phase 1 — Triage & Rollback Check (Gate 1)

```markdown
### Incident Snapshot
- **Symptom / Impact:** <1–2 lines>
- **Ticket:** <ID / link, or "None">
- **Prod base branch:** `origin/<prod-base>` | **Backport branch:** `<develop/staging or "None">`
- **Local git:** `<branch>` (`<clean | uncommitted changes noted>`)
- **Rollback vs. Patch:** <"Patch forward (Recommended)" or "Consider reverting `<sha>` / toggling flag `<key>` instead — faster and safer.">

### Root Cause
- **Location:** `<file>:<line>` (`<Confirmed | Hypothesis>`)
- **Why:** <1–2 crisp lines>

### Proposed Minimal Patch
- **Change:** <1–2 lines — strictly minimal, no unrelated cleanup>
- **Side effects / Blast radius:** <short> | **Risk:** `<Low | Medium | High>`
- **Rollback plan:** <e.g. "Revert this single commit (`git revert <sha>`) and redeploy; no DB migration involved.">
- **Deferred follow-up:** <deeper fix to track separately, or "None">

Confirm to branch `hotfix/<name>` off `origin/<prod-base>` and apply this patch?
```

---

## Phase 4 — Pre-Push Gate (Gate 2)

```markdown
### Ready for Urgent MR
- **Branch:** `hotfix/<name>` → target `<prod-base>`
- **Commit:** `fix(<scope>): <short summary>`
- **Diff:** `<N>` file(s) (`+<add>` / `-<del>`)

### Verification
- [x] `<command>` — passed
- [ ] Skipped for speed: `<command, if any — will run in CI>`
- [ ] Manual check (if any): `<item>`

### Rollback Plan
- <1–2 lines>

### Proposed GitLab MR
**Title:** `[HOTFIX] fix(<scope>): <short summary>`
> (include rendered GitLab MR body below)

Confirm to **commit, push, and open the urgent MR**? *(Will not auto-merge.)*
```

---

## GitLab Hotfix MR Description Template

```markdown
## 🚨 Hotfix Summary
<1–2 sentences: what broke in production and what this minimal patch changes.>

## Incident / Ticket
- <ID / link, or omit>

## Root Cause
<1–2 sentences citing `<file>:<line>`.>

## Changes (Minimal)
- `<file>`: <exact minimal change>

## Risk & Rollback Plan
- **Risk:** `<Low | Medium | High>`
- **Side effects:** <short or "Isolated to the failing path.">
- **Rollback:** `git revert <commit-sha>` and redeploy *(note any flag/migration considerations)*.

## Verification
- [x] `<command>`
- [ ] Manual smoke check (if applicable)

## Post-Merge Checklist
- [ ] Verify fix in production
- [ ] Backport / cherry-pick into `<develop/staging>` *(omit if single-branch)*
- [ ] Track deeper follow-up fix *(omit if none)*
```

---

## Short Slack / Team Update (Ready to Paste)

```text
🚨 Hotfix MR ready for <short symptom>:
• Impact: <1 line>
• Fix: <1 line minimal change>
• Risk / Rollback: <Low/Med/High> — revertable via single commit
• MR: <mr-url> (targeting `<prod-base>`)
• Next: review & merge → monitor prod → cherry-pick to `<backport-branch>`
```

---

## Post-Merge Backport Reminder *(if applicable)*

```bash
git fetch origin
git checkout <backport-branch>
git pull origin <backport-branch>
git cherry-pick -x <commit-sha>
git push origin <backport-branch>
```
