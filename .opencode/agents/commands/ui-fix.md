---
description: Mobile-first Playwright browser check + @ui-ux-reviewer audit and auto-fix High/Medium UI/UX issues.
---

Target file: `$ARGUMENTS` (if empty, default to `index.html`).
Primary target: **Mobile (touch, portrait `390x844` and landscape `844x390`)**. Secondary target: **Desktop (`1440x900`)**.

Execute this loop without skipping steps:

1. Use Playwright MCP to open the target HTML file starting with Mobile portrait (`390x844`) and Mobile landscape (`844x390`), then Desktop (`1440x900`). Test touch/click on Start, joystick/movement, action buttons, and modals, and record any browser console/page errors.
2. Invoke `@ui-ux-reviewer` subagent with mobile-first priority to audit touch ergonomics (~44px+ targets), `100dvh`/safe-area spacing, HUD/joystick placement without blocking gameplay, modal readability (including Myanmar text), and state transitions using the Playwright findings and code.
3. As the main coding agent, fix all `High` and `Medium` severity UI/UX issues (prioritizing mobile layout/controls first) and console errors directly in the target file while keeping existing gameplay logic and state intact.
4. Re-run Playwright MCP on the updated file (starting with `390x844` and `844x390` mobile viewports) to verify fixes and confirm no `High` severity issues or console errors remain.
5. Summarize what was found on mobile vs. desktop, what was fixed, and any remaining `Low` items.
