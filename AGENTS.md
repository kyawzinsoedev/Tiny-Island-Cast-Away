# Project: Tiny Island Castaway

## Architecture & Tech Stack

- **Single-file HTML5 Game:** All HTML, CSS, and vanilla JavaScript live in `index.html` (no external build tools, frameworks, or CDN dependencies).
- **Rendering:** HTML5 `<canvas>` with `requestAnimationFrame` loop + HTML/CSS overlay modals and HUD.
- **Game States:** `INTRO` -> `PLAYING` -> modal/pause (`LORE`, `DIALOGUE`, `CRAFTING`) -> `ESCAPED` / `GAME_OVER` -> `RESTART`.

## World, Zones & Progression

- **World:** 3600×2600, single island ellipse (`rx=1620`, `ry=1150`, center 1800,1300). Player spawns on the south shore; camera is smoothed/clamped to world bounds.
- **Zone 1 — Sandy Shore (ကမ်းခြေ):** Start, campfire spot, parrot, Wood/Stone/Berry/Coconut, Note #1, crabs.
- **Zone 2 — Dense Forest (တောနက်ပိုင်း):** West compartment behind the brush wall at `x≈1419`; gap at `y≈1150` opens with **Stone Axe (ကျောက်ပုဆိန်)**. Hardwood, Vine, Resin, Notes #2–3, boars.
- **Zone 3 — Rocky Cave (ကျောက်ဂူ):** East compartment behind wall at `x≈2318`; gap at `y≈1300` opens with **Torch (မီးတုတ်)**. Dark overlay with torch light, Sail Cloth + Compass loot, Note #4, Crystal nodes, bats (repelled by torch light).
- **Zone 4 — High Cliff (တောင်ကုန်းမြင့်):** North strip behind wall at `y≈800`; gap at `x≈1800` opens with **Rope & Hook (ကြိုးနဲ့ ချိတ်)**. Signal Beacon + Note #5 at the top.
- **Gates:** Wall brush circles are solid except the gap segment, which is solid until its tool is crafted. Locked-gate approaches show a non-pausing Myanmar `interactionHint`/toast naming the required tool and recipe; movement slides per-axis via `isPointPassable`.
- **Raft lock:** Raft recipe is disabled until Sail Cloth + Compass are collected **and** the Signal Beacon is lit.
- **Weapons (auto-equip best):** Fists (1) → Stone Axe (2) → Stone Spear (3, range 92) → Crystal Blade (4). Attack uses the existing Harvest/Interact action when an animal is nearest.
- **Animals (update only in `PLAYING`):** Crab (shore), Boar (forest charge: windup → charge → tired), Cave Bat (cave, avoids torch light). Kills drop Food/meat; campfire radius is animal-safe.
- **Resources:** `wood, stone, food, hardwood, vine, resin, crystal` (generic `RESOURCE_DEFS` crafting); HUD top bar stays Wood/Stone/Food, specialty/loot items show in the crafting drawer.

## Hard Constraints (Never Break These)

1. **Mobile-First Viewport:** Always use `100dvh` (with `100vh` fallback) and `env(safe-area-inset-*)` padding so mobile browser address bars and notches never clip HUD or controls.
2. **Sharp Canvas Scaling:** Always scale `<canvas>` backing buffer using `window.devicePixelRatio` while keeping logical CSS coordinates intact.
3. **Touch Ergonomics:** Keep `touch-action: none` and `user-select: none` on game surfaces; ensure touch buttons and joystick zones are at least `44px x 44px` and never overlap HUD stats.
4. **Myanmar Typography:** Keep `line-height: 1.6` or higher on Myanmar script modals/dialogues so upper/lower diacritics never clip.
5. **State Integrity:** Pausing/opening modals must cleanly halt player movement and hazard timers without resetting inventory, day count, or crafted progress.

## Verification & Workflow

- Before finishing any UI/UX or gameplay change, verify both Mobile (`390x844`, `844x390`) and Desktop (`1440x900`) viewports and confirm **zero browser console errors**.
- Clean up or ignore temporary Playwright screenshot/log artifacts after verification.
