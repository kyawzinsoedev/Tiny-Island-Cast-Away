# Project: Tiny Island Castaway

## Architecture & Tech Stack

- **Single-file HTML5 Game:** All HTML, CSS, and vanilla JavaScript live in `index.html` (no external build tools, frameworks, or CDN dependencies).
- **Rendering:** HTML5 `<canvas>` with `requestAnimationFrame` loop + HTML/CSS overlay modals and HUD.
- **Game States:** `INTRO` -> `PLAYING` -> modal/pause (`LORE`, `DIALOGUE`, `CRAFTING`) -> `ESCAPED` / `GAME_OVER` -> `RESTART`.

## Hard Constraints (Never Break These)

1. **Mobile-First Viewport:** Always use `100dvh` (with `100vh` fallback) and `env(safe-area-inset-*)` padding so mobile browser address bars and notches never clip HUD or controls.
2. **Sharp Canvas Scaling:** Always scale `<canvas>` backing buffer using `window.devicePixelRatio` while keeping logical CSS coordinates intact.
3. **Touch Ergonomics:** Keep `touch-action: none` and `user-select: none` on game surfaces; ensure touch buttons and joystick zones are at least `44px x 44px` and never overlap HUD stats.
4. **Myanmar Typography:** Keep `line-height: 1.6` or higher on Myanmar script modals/dialogues so upper/lower diacritics never clip.
5. **State Integrity:** Pausing/opening modals must cleanly halt player movement and hazard timers without resetting inventory, day count, or crafted progress.

## Verification & Workflow

- Before finishing any UI/UX or gameplay change, verify both Mobile (`390x844`, `844x390`) and Desktop (`1440x900`) viewports and confirm **zero browser console errors**.
- Clean up or ignore temporary Playwright screenshot/log artifacts after verification.
