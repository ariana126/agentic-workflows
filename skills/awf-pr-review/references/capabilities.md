# External Capabilities & Fallbacks

Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reading GitLab MR & Existing Threads

1. **`glab` CLI (preferred):**
   - Check identity: `glab auth status` (comments will be posted under this user's account).
   - MR metadata (including `diff_refs`, author, description, assignees):
     ```bash
     glab api "projects/:fullpath/merge_requests/<iid>"
     ```
   - MR diff:
     ```bash
     glab mr diff <iid>
     ```
   - Existing discussion threads (to avoid duplicating open comments):
     ```bash
     glab api "projects/:fullpath/merge_requests/<iid>/discussions?per_page=100"
     ```
2. **GitLab MCP server** (if configured and `glab` is unavailable).
3. **Fallback (git + user):** If neither works, inspect `git diff origin/<target>...HEAD` locally and ask the user to paste the MR description and any relevant existing comments.

---

## 2. Reading Linked Jira Tickets & Specs

1. **Jira MCP / Atlassian plugin** — preferred for private Jira instances.
2. **Jira CLI** (e.g., `twg`, `acli`, `jira`) if installed and authenticated.
3. **Browser automation tool** (if logged in).
4. **Web fetch tool** — public pages only.
5. **Fallback:** Ask the user to paste the ticket title, description, and AC.

---

## 3. Posting Review Comments to GitLab

> **Never post before Gate 2 approval.** All `glab` actions execute as the **authenticated user**.

### A. Inline discussion comment (added/modified line)
Use `base_sha`, `start_sha`, and `head_sha` from the MR's `diff_refs`:

```bash
glab api --method POST "projects/:fullpath/merge_requests/<iid>/discussions" \
  -f "body=<markdown_body>" \
  -f "position[position_type]=text" \
  -f "position[base_sha]=<base_sha>" \
  -f "position[start_sha]=<start_sha>" \
  -f "position[head_sha]=<head_sha>" \
  -f "position[old_path]=<path>" \
  -f "position[new_path]=<path>" \
  -F "position[new_line]=<line_number>"
```
*(For deleted lines, pass `-F "position[old_line]=<line_number>"` instead of `new_line`. For multi-line suggestions, anchor on the final line and use GitLab's `suggestion:-N+0` fence.)*

### B. Top-level summary comment
```bash
glab mr note <iid> -m "<summary_markdown>"
```

### C. Optional assignee / approval (only if explicitly confirmed by user)
```bash
glab mr update <iid> --assignee "<username>"
# Approve only if user explicitly confirmed:
glab mr approve <iid>
```

### D. Fallback (manual copy-paste)
If `glab` is unavailable, lacks permission, or the Discussions API rejects a line position, do **not** drop the comment. Print it cleanly in chat grouped by `file:line` so the reviewer can paste it directly into GitLab.
