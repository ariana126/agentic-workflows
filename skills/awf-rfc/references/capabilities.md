# External Capabilities & Fallbacks

Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reading Existing Docs, Tickets & Specs

1. **Confluence / Jira:** Atlassian MCP or CLI (`twg`, `acli`, `jira`).
2. **Notion:** Notion MCP (if installed).
3. **Web pages:** Browser automation tool (if logged in) → web fetch (public pages only).
4. **Fallback:** Ask the user to paste the relevant excerpt.

> Never bypass authentication, SSO, VPN, or CAPTCHAs.

---

## 2. Saving or Publishing the Approved RFC

> **Never save or publish before Gate 2 approval.**

- **Repo Markdown file:** Write to the user-approved path (e.g., `docs/rfcs/001-<slug>.md`, following existing repo numbering if present). Do not commit unless explicitly asked.
- **Confluence:** Atlassian MCP or `twg` CLI (with space key / parent page ID).
- **Notion:** Notion MCP (if installed).
- **GitLab Issue:** `glab issue create --title "RFC: <title>" --description "<body>" --label "rfc" --yes`
- **GitHub Issue:** `gh issue create --title "RFC: <title>" --body "<body>" --label "rfc"`
- **Fallback (Copy-Paste):** Print the complete RFC in clean Markdown ready to paste anywhere.
