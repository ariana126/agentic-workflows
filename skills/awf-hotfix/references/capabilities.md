# External Capabilities & Fallbacks

Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reading Incident Ticket / Logs

1. **Jira MCP / Atlassian plugin** → Jira CLI (`twg`, `acli`, `jira`) → browser (if logged in) → ask user to paste.
2. Always **redact** tokens, cookies, passwords, and PII from logs before pasting into an MR or Slack update.

---

## 2. Browser UI Verification (if UI incident)

1. **Browser automation tool** (Chrome DevTools MCP / Playwright MCP / built-in browser): reuse running dev server, confirm fix + zero new console/network errors.
2. **Fallback:** List exact 2–3 manual smoke-test steps and mark as `Manual — pending user check`.

---

## 3. Urgent GitLab Merge Request Creation

1. **`glab` CLI (preferred):**
   - Check `glab auth status` first.
   - After pushing and getting **Gate 2** approval:
     ```bash
     glab mr create \
       --title "<title>" \
       --description "<description>" \
       --target-branch "<prod-base>" \
       --source-branch "<hotfix-branch>" \
       --label "hotfix" \
       --yes
     ```
     *(Omit `--label "hotfix"` if the project doesn't use that label or `glab` rejects it; add `--draft` only if requested.)*
2. **GitLab MCP server** (if configured and `glab` is unavailable).
3. **Fallback:** Push branch and print ready-to-paste MR title, description, and target branch.
