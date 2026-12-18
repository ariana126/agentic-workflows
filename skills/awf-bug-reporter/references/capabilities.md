# External Capabilities & Fallbacks

Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reproducing UI Bugs (Read-Only)

1. **Browser automation tool** (Chrome DevTools MCP, Playwright MCP, or host built-in browser tool):
   - Reuse an already running dev server when possible.
   - Follow the suspected reproduction steps.
   - Capture **console errors**, failing **network requests** (redact auth headers/tokens/PII!), and a screenshot if helpful.
2. **Fallback:** Provide exact minimal manual reproduction steps and mark status as `Code-confirmed (needs manual verification)` or `Unverified`.

---

## 2. Reading Existing Docs, Tickets & Links

1. **Jira / Confluence:** Jira/Atlassian MCP or CLI (`twg`, `acli`, `jira`).
2. **Web pages:** Browser automation tool (if logged in) → web fetch (public pages only).
3. **Fallback:** Ask the user to paste the relevant excerpt or log snippet.

> Never bypass authentication, SSO, VPN, or CAPTCHAs. Always redact secrets, tokens, cookies, and PII from evidence before publishing.

---

## 3. Publishing the Approved Bug Report

> **Never create an issue before Gate 2 approval.**

### A. Jira
1. **Jira MCP / Atlassian plugin** — create issue with project key, issue type `Bug`, summary, description, priority, labels, and optional component/assignee.
2. **Jira CLI** (`twg`, `acli`, `jira`) if installed and authenticated.
3. If Jira requires mandatory custom fields, ask once or fall back to copy-paste.

### B. GitLab Issues
1. **`glab` CLI** (verify `glab auth status` first):
   ```bash
   glab issue create \
     --title "<title>" \
     --description "<description>" \
     --label "bug,<extra-labels>" \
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
     --label "bug,<extra-labels>"
   ```
2. **GitHub MCP server** (if configured and `gh` is unavailable).

### D. Other Trackers (Linear, Notion, etc.)
- Use the corresponding MCP server/CLI if installed and requested by the user.

### E. Fallback (Copy-Paste)
- If no integration is available or creation fails, output the exact report in a clean copyable Markdown block and mention the missing tool/auth briefly.
