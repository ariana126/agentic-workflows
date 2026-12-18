# Triage & Confirmation Templates

Keep every section crisp and decision-focused.

---

## Phase 2 — Triage & Action Plan (Gate 1)

```markdown
### MR Health Snapshot
- **MR:** `!<iid>` — <title> (`<source>` → `<target>`)
- **Ticket:** <ID / link, or "None linked">
- **Conflicts:** `<None | Yes — N file(s)>`
- **Pipeline:** `<Passed | Failed (job names) | Running | None>`
- **Unresolved threads:** `<M>`
- **Local git:** `<branch>` (`<clean | uncommitted changes noted>`)
- **Posting account:** `@<glab_user>` *(or "Manual copy-paste fallback")*

### 1. Unresolved Comments
| # | Location | Reviewer | Classification | Planned Action (Recommended) | Draft Reply |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `src/cart.ts:42` | `@ali` | `Fix` | Guard empty array before `reduce` + add unit test. | "Fixed in `<sha>` — added empty-array guard and regression test." |
| 2 | `src/api.ts:19` | `@sara` | `Reply only` | No code change (intentional per PROJ-210). | "Kept as-is because PROJ-210 requires preserving `null` for unset values." |
| 3 | `src/ui.tsx:88` | `@ali` | `Needs decision` | Rec: extract helper; alt: leave inline for smaller diff. | *(after decision)* |

### 2. Merge Conflicts *(omit if none)*
- **Strategy (Recommended):** `git merge origin/<target>` *(preserves history & inline comment anchors; reply if you prefer `rebase`).*
- `<file>`: <1-line summary of conflict & planned resolution>

### 3. Failing Pipeline *(omit if passed)*
- **Job `<name>`:** `<Caused by this MR | Likely flaky / unrelated>` — <1-line root error> → **Plan:** <fix or retry>.

**Confirm:** Approve this plan, or tell me any overrides (e.g. `skip #2`, `reply only on #3`, `use rebase`)?
```

---

## Phase 5 — Pre-Push & Reply Confirmation (Gate 3)

```markdown
### Ready to Update `!<iid>`
- **Branch:** `<source>`
- **Commit:** `<e.g. fix(cart): address review comments and resolve merge conflicts>`
- **Push:** `<git push | git push --force-with-lease>`
- **Post as:** `@<glab_user>`

### Changes
- `<file>`: <what changed>
- **Conflicts resolved:** `<file(s), or "None">`

### Verification
- [x] `<command>` — passed
- [x] Conflict markers check — clean
- [ ] Manual check (if any): `<item>`

### Replies & Thread Resolution
| # | Location | Action | Draft Reply |
| :--- | :--- | :--- | :--- |
| 1 | `src/cart.ts:42` | Reply + **Resolve** | "Fixed in `<sha>` — added empty-array guard and unit test." |
| 2 | `src/api.ts:19` | Reply (**Leave open**) | "Kept as-is because PROJ-210 requires preserving `null` for unset values." |

**Confirm** to commit, push, and post/resolve the threads above? *(This will not merge the MR.)*
```
