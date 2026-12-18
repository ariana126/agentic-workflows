# External Capabilities & Fallbacks

Different host tools expose different integrations (MCP servers, CLIs, browser automation). Always pick the **first available** option in each chain and fall back cleanly without inventing data.

---

## 1. Reading Jira Tickets & Web Pages

1. **Jira MCP / Atlassian plugin** (e.g., Jira issue get tool) — preferred for private/company Jira instances.
2. **Jira CLI** (e.g., `acli`, `jira`) if installed and authenticated.
3. **Browser automation tool** (if it can open the URL with an existing logged-in session).
4. **Web fetch tool** — works for public pages/issues only. If it returns a login screen, 401/403, or empty JS shell, treat it as unreadable.
5. **Fallback (ask user):** Tell the user briefly that the page is inaccessible (e.g., requires auth/VPN) and ask them to paste:
   - Title & description
   - Acceptance criteria / reproduction steps
   - Relevant comments or screenshots/error logs

> Never attempt to bypass authentication, SSO, VPN, or CAPTCHAs.

---

## 2. Browser / Manual UI Testing

Use when reproducing or verifying a frontend/UI bug.

1. **Browser automation tool** (e.g., Chrome DevTools MCP, Playwright MCP, or host built-in browser tool):
   - Confirm whether the local dev server is already running (do not silently leave orphan servers running; ask or reuse the existing URL if unsure).
   - Navigate to the target page and execute the reproduction steps.
   - Check browser **console errors** and failing **network requests**.
   - Capture a screenshot when helpful for confirmation.
   - In Phase 5, repeat the exact same flow after the fix and confirm the bug is gone with no new errors.
2. **Fallback (user manual check):**
   - Provide the exact URL and minimal numbered click-by-click steps.
   - Specify what to inspect (visible state, DevTools Console, Network tab).
   - Clearly label the check as `Manual — pending user verification`.

---

## 3. GitLab Merge Request Creation

1. **`glab` CLI (preferred):**
   - Verify authentication first with `glab auth status` (if not authenticated, ask the user to run `glab auth login` or use the fallback).
   - Detect the default/target branch from git/GitLab if not specified by the user.
   - After pushing the branch and getting **Gate 4** approval, create the MR:
     ```bash
     glab mr create \
       --title "<title>" \
       --description "<description>" \
       --target-branch "<target>" \
       --source-branch "<branch>" \
       --yes
     ```
     - Add `--draft` if the user wants a draft MR.
     - Add `--remove-source-branch` only if the user asks or repo convention expects it.
     - Return the resulting MR URL.
2. **GitLab MCP server** (if `glab` is unavailable and a GitLab MCP tool is configured).
3. **Fallback (manual MR):**
   - Push the branch (`git push -u origin <branch>`) after Gate 4 approval.
   - Print the ready-to-paste MR **title**, **description**, and the GitLab "New Merge Request" URL printed by `git push` (if available).
