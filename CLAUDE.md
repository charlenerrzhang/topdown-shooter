# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Pixel Siege — a retro 2D top-down shooter that runs entirely client-side from a single self-contained HTML file (`topdown-shooter.html`). No build step, no package manager, no external assets or CDN dependencies. All sprites are pixel-art generated procedurally in code, not loaded image files.

Controls: arrow keys move, mouse aims, click or click-and-hold fires.

## Commands

There is no build, lint, or test tooling in this repo — it's a single static HTML file.

- **Run it**: open `topdown-shooter.html` directly in a browser (double-click, or `Start-Process topdown-shooter.html` on Windows). No server needed.
- **Verify changes**: there's no committed test suite. This environment has Chrome and Python's `websocket-client` available, which is enough to drive the page headlessly over the Chrome DevTools Protocol (`chrome.exe --headless=new --remote-debugging-port=... --remote-allow-origins=*`) and check `window.__errors`-style hooks, inspect live game-state variables (e.g. `gameState`, `player`, `enemies`), and capture screenshots. Prefer that kind of live check over a pure code read when validating gameplay-affecting changes, since bugs here tend to be runtime/logic issues (bad collision math, wrong state transitions) rather than syntax errors.

## Architecture

Everything lives in one `<script>` block in `topdown-shooter.html`, organized top-to-bottom into banner-commented sections. There are no classes/modules — entities are plain objects in flat arrays, and systems are plain functions operating on shared top-level state. Reading the file section-by-section in order is the fastest way to understand it:

- **Sprite system**: pixel-art frames are not hand-authored bitmaps — `makeHumanoidGrid(pose, skin, bodyLight, bodyDark)` procedurally generates a 12x16 grid of palette-index pixels for a given pose (`idle`/`walk0`/`walk1`/`shoot`), which `bakeSprite()` rasterizes once into an offscreen `<canvas>`. `buildEntitySprites()` calls this per entity kind (`player`, `chaser`, `shooter`, `tank`) with different palette colors/pixel size and caches the baked frames in the `SPRITES` lookup (`SPRITES[kind][animState][frameIndex]`). Animation state per-entity is picked each frame in `updateAnim()` based on movement/fire-timer state. The player's gun is a separate baked sprite (`GUN_SPRITE`) rotated independently around the player to track the mouse; enemies just flip horizontally based on movement direction.
- **Game state machine**: a single `gameState` string (`MENU` / `PLAYING` / `LEVEL_COMPLETE` / `GAME_OVER` / `WIN`), transitioned only through `enterState(next)`, which centralizes all entry/exit side effects (resetting arrays, populating overlay DOM text, showing/hiding screens). Never set `gameState` directly — always go through `enterState` so cleanup stays consistent. Full-screen menu/win/game-over/level-complete UI is plain HTML/CSS overlay `<div>`s toggled via a `hidden` class; the in-game HUD (health/level/score) is drawn on canvas every frame instead, since it changes continuously during `PLAYING`.
- **Entities**: `player` is a singleton object; `enemies`, `bullets`, `enemyBullets`, `particles` are flat arrays, compacted once per frame with `.filter()` rather than spliced mid-iteration. Enemies carry a `kind` field (`chaser`/`shooter`/`tank`) used to look up both `SPRITES[kind]` and `ENEMY_DEFS[kind]` (stats: hp/speed/radius/damage/etc.) — keep those two lookups in sync if a new enemy kind is added.
- **Enemy AI**: dispatched by `kind` in `updateEnemyAI()`. `chaser`/`tank` both use `aiSeek()` (pure chase-toward-player, tuned differently per kind); `shooter` uses `aiShooter()` (keeps a preferred distance and fires timed projectiles into `enemyBullets`). Spawn points are picked just outside the canvas on a random edge via `pickSpawnPointRect()`, so enemies arrive from varied angles.
- **Levels**: the `LEVELS` array is fully declarative — each level is a list of `{type, delay}` spawn entries (built with the `s()` helper). A spawn director inside `updatePlaying()` accumulates `levelState.timer` and pushes enemies as their delay elapses; a level is considered clear once all its spawns are used and `enemies` is empty, which advances to `LEVEL_COMPLETE` (or `WIN` after the final level). Difficulty is hand-tuned directly in this data (more/faster spawns, later levels introducing `shooter` then `tank`) rather than computed.
- **Combat**: all collision is circle-vs-circle (`circleHit()`) — cheap and matches the blocky sprite style. `updateCombat()` runs player-bullets-vs-enemies, enemy-contact-vs-player, and enemy-projectiles-vs-player each frame. Player has an `invulnTimer` i-frame window after taking damage to avoid multi-hit-per-frame kills. Hit feedback (flash via `ctx.filter`, knockback impulse, particle bursts) is intentionally simple — no damage-number popups.
- **Render order** (`render()` → `drawWorld()`): baked background → enemies → player (body sprite, then rotated gun) → player bullets → enemy bullets → particles → HUD (canvas text/health bar, only during `PLAYING`).
- **Palette**: one shared `PALETTE` object (index → hex) reused by every baked sprite, so new sprites/enemy kinds should pull colors from it rather than introducing ad hoc hex values, to keep the retro look consistent.

## Git / GitHub workflow

This project is tracked in git and pushed to GitHub (`github.com/charlenerrzhang/topdown-shooter`, public) as the working save point. As you make changes, commit and push regularly rather than batching everything into one commit at the end — after each meaningful, working change (a feature added, a bug fixed, a tuning pass), stage it, write a clean and descriptive commit message explaining *why* the change was made, and push to `origin`. The goal is that work is never sitting only in the working tree: GitHub should always reflect a recent, recoverable checkpoint so a bad change can be reverted without losing everything since the last save. Don't let uncommitted changes pile up across multiple edits. The git identity for this repo is set locally (not globally): `Charlene Zhang <charlenezhang2004@gmail.com>`. Pushes go through the `gh` CLI, which is already authenticated.
