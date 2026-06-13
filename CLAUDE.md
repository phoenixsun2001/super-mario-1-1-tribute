# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file HTML5 Canvas platformer — a tribute to Super Mario Bros World 1-1. Everything lives in `index.html` (~720 lines): markup, CSS, and the full game engine in one inline `<script>`. Run with `open index.html` (macOS) or by opening the file in any browser. **No build step, no dependencies, no server, no package.json.**

**Asset policy (important):** all graphics are drawn procedurally with Canvas primitives, and all sound is synthesized at runtime with the Web Audio API. Do NOT add external sprite sheets, music files, or reproduced Nintendo assets. New art = new `fillRect` drawing code; new sound = new `tone()`/`seq()` calls.

## Running & testing

- Run: `open index.html`.
- No linter, no in-repo test suite. The game is verified via headless Chrome automation (puppeteer-core driving the system Chrome at `/Applications/Google Chrome.app/...`). Pattern: launch headless, listen on `pageerror` + `console(error)` to catch JS errors, `page.evaluate()` to read/mutate game globals (`state`, `player`, `enemies`, `LV`, `camX`, `T`…), `page.keyboard` for input, `page.screenshot()` for visual checks. To test win/edge paths efficiently, `evaluate` to teleport the player (`player.x=…; player.y=…`) instead of playing through.

## Architecture (top-to-bottom of the `<script>`)

The file is organized in commented sections that run in this order:

1. **Constants** — `T` (tile-type enum), `SOLID` set, physics tuning (`GRAVITY`, `JUMP_V`, `MAX_RUN`, `STOMP_BOUNCE`, `ENEMY_SPEED`, `JUMP_BUFFER_FRAMES`, `COYOTE_FRAMES`…). **Tune game feel here.**
2. **Input** — `keys` state plus `jumpBuffer`/`coyoteTimer` (input buffering + coyote time make jumps feel responsive; do not regress these). Keyboard (`bindKey`) and touch (`bindTouch`) both write the same `jumpBuffer`.
3. **Audio** — `tone()`/`seq()` synth and the `SFX` map. `initAudio()` must run from a user gesture (first keydown/click).
4. **Level** — `LV` object + `buildLevel()`. The level is **procedural**: lay a ground floor minus pit ranges, then stamp features via `set`/`pipe`/`stair` and push enemies to `LV.spawns`. `buildLevel()` clears `spawns`/`decor` at the top so it is **idempotent** (called both at load and on every `startGame`). `snapshotLevel()`/`resetLevelTiles()` snapshot the tile grid so death respawn restores smashed blocks and collected coins.
5. **Entities** — `player`, `enemies`, `items`, `particles`, `floaters` arrays; `newPlayer()` / `makeEnemy()`.
6. **Collision** — `moveX`/`moveY` do axis-separated AABB-vs-tile resolution. `moveY` records `e.headBump` (tile hit from below → `bumpBlock`) and sets `e.onGround`. `bumpBlock` handles `?`-block → coin/mushroom, brick break (big Mario only).
7. **Update** — `update()` switches on `state` (`title|play|dying|win|win-idle|dead`). `updatePlayer` is the core: input → jump → gravity → move/collide → collect coins → enemy hits → pit/flag checks.
8. **Render** — `render()` draws sky + parallax decor, then the world translated by `-camX` (plus screen shake). Every tile/entity has a dedicated procedural draw function.
9. **Loop** — fixed-timestep accumulator (`STEP = 1000/60`): `update()` steps physics in 60 fps chunks, `render()` runs once per rAF. Keep `update` frame-rate independent.
10. **UI** — overlay show/hide, HUD, and `godRowHTML()`/`setGodUI()`/`bindGodToggle()` for the invincibility toggle. `showOverlay()` rebuilds the overlay innerHTML, so `#start-btn` and `#god-toggle` must be re-bound after each rebuild.

## Extension points

- **Add a tile type:** add to `T`, set solidity in `SOLID`, add a `case` in `drawTile()`, stamp it in `buildLevel()`. Note `T.FLAGBASE` is deliberately **non-solid** so the player can walk to the flagpole x-coordinate to trigger the win.
- **Add an enemy type:** add a `type` to `makeEnemy()` (set w/h/vx; add `homeY`/`t` if it floats), add an update branch in `updateEnemies()` (gravity-free types must `continue` before the generic move code), decide stomp behavior in `checkEnemyHits()`/`stompEnemy()`, add a branch in `drawEnemy()`. Existing kinds: `goomba` (walks, stompable), `koopa` (stomp → shell → kickable), `flyer` (floats, stompable), `spiny` (walks, **not** stompable — hurts the player).
- **God mode:** `godMode` flag (start-screen `#god-toggle` button or `G` key at runtime). When on, `player.star` is held >0 each frame (→ `checkStarStomp` instakills enemies on contact + rainbow tint), and falling into a pit respawns at `player.lastSafeX/lastSafeY` instead of dying.

## Reachability constraints (level design)

Max jump height ≈ `JUMP_V²/(2·GRAVITY)` ≈ 3.7 tiles; run-jump horizontal reach ≈ 5.9 tiles. **Keep all passable obstacles within these bounds:** tallest pipe = 3 tiles, pits = 2 tiles wide. Brick platforms at row 9 are reachable from adjacent pipe tops (row 10/11), not directly from the ground. The end staircase rises +1 tile per step. Never introduce a wall/pit the player cannot clear.
