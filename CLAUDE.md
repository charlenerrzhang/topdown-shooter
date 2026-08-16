# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Pixel Siege is a retro 2D top-down shooter that lives entirely in `topdown-shooter.html` — a single self-contained file with no build step, no server, no dependencies, and no package manager. There is nothing to install or compile.

## Running / testing

Open `topdown-shooter.html` directly in a browser (double-click it, or `start topdown-shooter.html` on Windows) to play and verify changes. There is no test suite, linter, or build command — manual playtesting in the browser is the only verification method. After any gameplay change, actually play through it (survive a wave, take damage, kill each enemy type, complete/lose a level) to confirm it works, since nothing else will catch a regression.

## Architecture

Everything — markup, CSS, and game logic — is in one `<script>` block at the bottom of `topdown-shooter.html`, organized top-to-bottom into clearly commented sections:

1. **Config/constants** — canvas size, fire cooldown, bullet speed/damage.
2. **Sprite generation** — there are no image assets. `makeHumanoidGrid`/`makeGunGrid` build pixel grids procedurally, `bakeSprite` rasterizes a grid onto an offscreen `<canvas>` using the numeric `PALETTE`, and `buildEntitySprites` bakes idle/walk/shoot frame sets per entity kind into the global `SPRITES` object. `bakeBackground` similarly pre-renders the arena background once.
3. **Enemy defs & level data** — `ENEMY_DEFS` holds per-enemy-kind stats (hp, speed, radius, damage, score value). `LEVELS` is an array of wave definitions, each a list of `s(type, delay)` spawn entries (delay is seconds from level start). Enemy kinds: `chaser` (fast melee), `shooter` (keeps distance, fires projectiles), `tank` (slow, tough, high contact damage).
4. **Input** — keyboard (`keys` Set, arrow keys only) for movement, mouse position/button for aim and fire.
5. **Entity factories** — `makePlayer()` / `makeEnemy(kind, x, y)` build fresh state objects; enemies spawn just off the four canvas edges via `pickSpawnPointRect`.
6. **AI** — `aiSeek` (chaser/tank: beeline for player) and `aiShooter` (kite at `keepDistance`, fire when in range), dispatched by `updateEnemyAI`.
7. **Combat** — `updateCombat()` does all circle-vs-circle collision (bullets↔enemies, enemies↔player, enemy bullets↔player) each frame; `applyPlayerDamage` handles hp/lives/invulnerability/game-over transition.
8. **Update loop** — `update(dt)` → `updatePlaying(dt)` drives player movement/firing, enemy AI/animation, bullets, particles, screen shake, and the level's spawn timeline; when a level's spawns are exhausted and no enemies remain, it advances to `LEVEL_COMPLETE` or `WIN`.
9. **Render** — `render()` clears and redraws the pre-baked background, world (enemies, player, bullets, particles), and HUD (level, score, hp bar, lives) every frame; screen shake is a random translate applied around the draw calls.
10. **Game state machine** — `gameState` is one of `MENU` / `PLAYING` / `LEVEL_COMPLETE` / `GAME_OVER` / `WIN`. `enterState(next)` hides/shows the matching overlay `<div class="screen">` and resets or preserves game state as appropriate. UI buttons (`btn-start`, `btn-next`, `btn-retry`, etc.) call `enterState` directly.
11. **Bootstrap** — wires button listeners, then starts a single `requestAnimationFrame` loop (`loop(ts)`) that computes `dt` (clamped to 0.05s), calls `update(dt)`, then `render()`.

### Conventions to preserve

- Keep everything in the one HTML file — do not split into separate JS/CSS files or introduce a bundler/build step; that would break the "just open it in a browser" design goal.
- New sprites go through the procedural pixel-grid pipeline (grid → `bakeSprite` → cached canvas), not external image files.
- New enemy types follow the existing pattern: add an entry to `ENEMY_DEFS`, a case in `updateEnemyAI`, sprite frames via `buildEntitySprites`, and reference the kind string from `LEVELS` spawn lists.
- Numeric `PALETTE` keys (not raw hex strings) are used inside sprite grids so colors stay centralized and reusable across entities.
