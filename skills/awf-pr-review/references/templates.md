# Review Templates & Inline Comment Format

Keep every comment tight, actionable, and respectful.

---

## Phase 1 — Focus Alignment (Gate 1)

```markdown
### MR Snapshot
- **MR:** `!<iid>` — <title> (by `@<author>`)
- **Branch:** `<source>` → `<target>`
- **Ticket:** <ID / link, or "None linked">
- **Size:** `<N>` files (`+<add>` / `-<del>`) | **Open threads:** `<M>`
- **What it does:** <1–2 lines>
- **Repo rules found:** `<e.g. AGENTS.md, eslint.config.js, tsconfig.json>`
- **Posting account:** `@<glab_user>` *(or "Manual copy-paste fallback")*

**Focus (Recommended default):** Product AC + High/Medium engineering risk + repo rules (skip nitpicks).

Reply **`go`** to use the default, or tell me what to emphasize (e.g. security, performance, migration, UI states, strictness).
```

---

## Inline Comment Card (Posted on GitLab or Copy-Paste)

````markdown
### <🔴 Blocker | 🟠 High | 🟡 Medium | 🔵 Low> — <Short, clear title>

**Category:** `<Product | Engineering | Repo Rule | Security | Performance | Migration | Tests>` · **Risk:** `<High | Medium | Low>` · **Owner:** `@<author>`

<1–3 crisp sentences explaining what is wrong and why it matters. If it is a repo rule violation, cite the rule/file.>

**Suggested fix:**
```suggestion:-0+0
<exact replacement line(s)>
```
````

*(Notes:*
- *Use a normal language fence like `` ```ts `` instead of `` ```suggestion:-0+0 `` if the fix spans non-contiguous lines or requires a design choice.*
- *Omit **Suggested fix** if the comment asks a product/contract question rather than prescribing code.)*

---

## Top-Level Summary Note (Optional)

```markdown
### Review Summary — <Approve | Approve with comments | Request changes>

- **Blockers:** `<N>` · **High:** `<N>` · **Medium:** `<N>` · **Low:** `<N>`
- **Highlights:** <1 short bullet of what looks good / well-tested>
- **Key items:** <1–2 short bullets summarizing the main points, or "No blocking issues found.">
```

---

## Phase 3 — Pre-Post Approval (Gate 2)

```markdown
### Proposed Review for `!<iid>`
- **Verdict:** `<Approve | Approve with comments | Request changes>`
- **Post as:** `@<glab_user>` *(via `glab`)*

| # | Location | Severity | Risk | Category | Title |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `src/cart.ts:42` | 🔴 Blocker | High | Engineering | Null total when last item is removed |
| 2 | `src/checkout.tsx:18` | 🟡 Medium | Low | Product | Missing empty state when list is empty |

---

#### Comment #1 — `src/cart.ts:42`
> (rendered Inline Comment Card)

#### Comment #2 — `src/checkout.tsx:18`
> (rendered Inline Comment Card)

---

#### Top-Level Summary Note
> (rendered Top-Level Summary Note)

*(Optional: "Assign MR back to `@<author>`?" / "Approve MR?")*

**Confirm:** Post all, or tell me which to **edit / drop / downgrade** (e.g. `post 1, drop 2, add summary`)?
```
