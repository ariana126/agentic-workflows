# External Capabilities & Fallbacks

Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reading Linked Jira Tickets (if any)

1. **Jira MCP / Atlassian plugin** → Jira CLI (`twg`, `acli`, `jira`) → browser (if logged in) → ask user to paste.

---

## 2. Browser UI Sanity Check (if refactoring UI)

1. **Browser automation tool** (Chrome DevTools MCP / Playwright MCP / built-in browser): reuse running dev server, confirm identical UI behavior and zero new console/network errors.
2. **Fallback:** List exact manual sanity-check steps and mark as `Manual — pending user check`.

---

## 3. GitLab Merge Request Creation

1. **`glab` CLI (preferred):**
   - Check `glab auth status` first.
   - After pushing and getting **Gate 2** approval:
     ```bash
     glab mr create \
       --title "<title>" \
       --description "<description>" \
       --target-branch "<target>" \
       --source-branch "<branch>" \
       --yes
     ```
     *(Add `--draft` if requested.)*
2. **GitLab MCP server** (if configured and `glab` is unavailable).
3. **Fallback:** Push branch and print ready-to-paste MR title and description.
