# External Capabilities & Fallbacks

Different host tools expose different integrations (MCP servers, CLIs, browser automation). Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reading Jira Tickets, Specs & Web Pages

1. **Jira MCP / Atlassian plugin** — preferred for private Jira/Confluence pages.
2. **Jira CLI** (e.g., `twg`, `acli`, `jira`) if installed and authenticated.
3. **Browser automation tool** (if it can open the URL with an existing logged-in session).
4. **Web fetch tool** — public pages only. Treat login screens, 401/403, or empty JS shells as unreadable.
5. **Fallback (ask user):** Ask the user to paste the ticket title, description, AC, and relevant comments.

---

## 2. Reading Designs (Figma, etc.)

1. **Figma MCP / plugin** (if installed and a Figma URL is provided).
2. **Fallback (ask user):** Ask for a screenshot, exported specs, or brief description of layout/states (especially loading, empty, and error states).

> Never attempt to bypass authentication, SSO, VPN, or CAPTCHAs.

---

## 3. Browser / Manual UI Testing

Use in Phase 4 (QA) when the feature includes UI changes.

1. **Browser automation tool** (e.g., Chrome DevTools MCP, Playwright MCP, or host built-in browser tool):
   - Reuse an already running dev server when possible (do not leave orphan servers running silently).
   - Walk through the main user flow and key states (loading/empty/error/validation).
   - Check **console errors** and failing **network requests**.
   - Capture a screenshot when helpful for confirmation.
2. **Fallback (user manual check):**
   - Provide the exact URL and minimal numbered click-by-click steps mapped to `AC-*`.
   - Mark those items as `Manual — pending user check`.

---

## 4. GitLab Merge Request Creation

1. **`glab` CLI (preferred):**
   - Check authentication with `glab auth status` (if not logged in, ask the user to run `glab auth login` or use the fallback).
   - Detect the default/target branch if not specified.
   - After pushing and getting **Gate 4** approval:
     ```bash
     glab mr create \
       --title "<title>" \
       --description "<description>" \
       --target-branch "<target>" \
       --source-branch "<branch>" \
       --yes
     ```
     - Add `--draft` if requested.
     - Add `--remove-source-branch` only if requested or repo convention expects it.
     - Return the MR URL.
2. **GitLab MCP server** (if `glab` is unavailable and GitLab MCP is configured).
3. **Fallback (manual MR):**
   - Push the branch (`git push -u origin <branch>`) after Gate 4 approval.
   - Print the ready-to-paste MR **title**, **description**, and the GitLab "New Merge Request" URL.
