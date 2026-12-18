# External Capabilities & Fallbacks

Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reading Docs, Existing Tickets & Designs

1. **Jira / Confluence:** Jira/Atlassian MCP or CLI (`twg`, `acli`, `jira`).
2. **Figma / Design:** Figma MCP/plugin (if installed) → otherwise ask for screenshot/notes.
3. **Web pages:** Browser automation tool (if logged in) → web fetch (public pages only).
4. **Fallback:** Ask the user to paste the relevant excerpt.

> Never bypass authentication, SSO, VPN, or CAPTCHAs.

---

## 2. Publishing the Approved Task

> **Never create an issue before Gate 2 approval.**

Pick the tracker the user chose:

### A. Jira
1. **Jira MCP / Atlassian plugin** (e.g., create-issue tool) with project key, issue type (`Task`/`Story`), summary, description, priority, labels, and optional parent/epic/assignee.
2. **Jira CLI** (e.g., `twg`, `acli`, `jira`) if installed and authenticated.
3. If Jira requires mandatory custom fields not provided (e.g., sprint, team, component), ask the user once or fall back to copy-paste.

### B. GitLab Issues
1. **`glab` CLI** (verify `glab auth status` first):
   ```bash
   glab issue create \
     --title "<title>" \
     --description "<description>" \
     --label "<comma-separated-labels>" \
     --yes
   ```
   *(Add `--assignee "<user>"` or `--milestone "<name>"` only if requested.)*
2. **GitLab MCP server** (if configured and `glab` is unavailable).

### C. GitHub Issues
1. **`gh` CLI** (verify `gh auth status` first):
   ```bash
   gh issue create \
     --title "<title>" \
     --body "<description>" \
     --label "<comma-separated-labels>"
   ```
2. **GitHub MCP server** (if configured and `gh` is unavailable).

### D. Other Trackers (Linear, Notion, etc.)
- Use the corresponding MCP server/CLI if installed and requested by the user.

### E. Fallback (Copy-Paste)
- If no integration is available or creation fails, output the exact ticket body in a clean copyable Markdown block and mention the missing tool/auth briefly.
