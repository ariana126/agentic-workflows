# External Capabilities & Fallbacks

Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reading GitLab MR, Threads & Pipeline

1. **`glab` CLI (preferred):**
   - Check identity: `glab auth status` (replies/resolutions execute under this user's account).
   - MR metadata (`source_branch`, `target_branch`, `has_conflicts`, `merge_status`, `head_pipeline`):
     ```bash
     glab api "projects/:fullpath/merge_requests/<iid>"
     ```
   - All discussion threads (filter for `resolvable: true` and unresolved notes):
     ```bash
     glab api "projects/:fullpath/merge_requests/<iid>/discussions?per_page=100"
     ```
   - Latest MR pipelines & failing job logs:
     ```bash
     glab api "projects/:fullpath/merge_requests/<iid>/pipelines?per_page=5"
     glab api "projects/:fullpath/pipelines/<pipeline_id>/jobs?per_page=100"
     glab api "projects/:fullpath/jobs/<job_id>/trace"
     ```
     *(Or `glab ci status` once on the MR branch.)*
   - Check out MR branch:
     ```bash
     glab mr checkout <iid>
     ```
2. **GitLab MCP server** (if configured and `glab` is unavailable).
3. **Fallback (git + user):** Ask the user to paste the unresolved comments and failing CI job snippet; inspect conflicts locally with `git fetch origin`.

---

## 2. Reading Linked Jira Tickets

1. **Jira MCP / Atlassian plugin**
2. **Jira CLI** (`twg`, `acli`, `jira`)
3. **Browser automation tool** (if logged in)
4. **Web fetch tool** (public pages only)
5. **Fallback:** Ask the user to paste the ticket summary/AC.

---

## 3. Replying to Threads & Resolving on GitLab

> **Never post or resolve before Gate 3 approval.** All `glab` actions execute as the **authenticated user**.

### A. Reply to an existing discussion thread
```bash
glab api --method POST "projects/:fullpath/merge_requests/<iid>/discussions/<discussion_id>/notes" \
  -f "body=<reply_markdown>"
```

### B. Resolve a discussion thread (only when approved by user)
```bash
glab api --method PUT "projects/:fullpath/merge_requests/<iid>/discussions/<discussion_id>" \
  -F "resolved=true"
```

### C. Retry a flaky job (only if user explicitly asks)
```bash
glab api --method POST "projects/:fullpath/jobs/<job_id>/retry"
```

### D. Fallback (manual copy-paste)
If `glab` is unavailable or fails on any thread, do **not** drop the reply. Print the ready-to-paste reply under its `file:line` and note whether the user should click **Resolve thread**.
