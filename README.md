# Echo Maze — Pitch Site + Playable Prototype

A single, self-contained pitch page for **Echo Maze**, a browser arcade game by
Munder Difflin Interactive — with a genuinely playable prototype embedded inline.

> Navigate a top-down maze in the dark. One button sends a sonar ping that briefly
> reveals nearby walls, the exit, and enemies — then fades. You move on memory.

## Run it
Open `index.html` in any modern browser. No build step, no server, no dependencies.
Everything (page, styles, game, audio) lives in that one file. The only external
request is Google Fonts for type; remove the `<link>` tags in `<head>` to go 100%
offline and it falls back to system fonts.

## The prototype (in the "Play Now" section)
- **Ping** — `Space`, click/tap the canvas, or the on-screen `◉ PING` button. One sonar
  wave lights nearby walls, the exit, enemies, and power-ups, then fades. Unlimited pings.
- **Move** — arrow keys or `WASD`, or the on-screen D-pad.
- **Restart** — `R` or the ↻ button. **Sound** — toggle in the game top bar.
- **Win** — reach the green exit through all **10 levels** (difficulty ramps: bigger,
  denser mazes, more + faster enemies).
- **Lose** — the **Exposure** meter (top-left HUD) fills while an enemy is on you and
  bleeds back down when you break away; it filling completely = *consumed*. Getting
  touched is **not** instant death — enemies are escapable.
- **Hunters** (red) are only visible during a ping. They **patrol** until a ping (or bumping
  into you) locks them, then **pursue** by sound (BFS), and **lose the lock** if you break
  contact, cloak, or stay dark. A lock-on aura marks an active hunter.
- **Stalker** (amber, level 5+) — a blind Listener that **drifts toward the origin of your
  most recent ping** (every ping is audible). Stay silent and its trail goes cold; Cloak
  drops the trail; Freeze stops it. Mixes with Hunters on later levels.
- **Power-ups** (visible when pinged, picked up on touch, with HUD countdowns):
  - **❄ Freeze** (icy diamond) — freezes all enemies so you can slip past.
  - **◐ Cloak** (violet ring) — enemies can't detect you and drop any lock/trail.
- **Score + 3 stars** per level from time, pings used (rewards efficient pinging), and
  exposure taken — shown on the level-complete screen. **Best score/stars persist per level
  in `localStorage`** (`echomaze_v3_best`; reads/writes wrapped in try/catch) and show on the
  level banner.
- Every level is **guaranteed solvable**: perfect mazes with connectivity-preserving braiding;
  a built-in self-test asserts the exit and every power-up are reachable on all 10 levels
  (`window.__ECHO_SELFTEST` — `allSolvable`).
- WebAudio "blip" per ping (distinct when an enemy is near / on pickup). Respects
  `prefers-reduced-motion`.

## Embedded real assets (`assets/`)
Real captured gameplay is now embedded (self-contained, local relative paths, no CDNs):
- `assets/echo-maze-loop.webm` — **hero clip** (~3–5s loop): a ping reveals a corridor +
  hunter, a Freeze pickup ices it over, the player slips past, fade to dark. Autoplays
  muted/looping; captured headless from the real running game via MediaRecorder.
- `assets/hero-poster.png` — hero poster + `prefers-reduced-motion` / no-webm fallback.
- `assets/shot-dark.png`, `assets/shot-ping.png`, `assets/shot-enemy.png` — the 3
  screenshots in the Gameplay Strip (dark maze · ping mid-reveal · hunter encounter).

### Swapping in your own polished assets
The embed sits on **DROP-IN swap points** (search `index.html` for `DROP-IN`):
- **Hero** (16:9): replace the `<source src="assets/echo-maze-loop.webm">` and the
  `poster="assets/hero-poster.png"` (and the `<img>` fallback) — keep the `<figure>`.
- **Screenshots** (4:3 ×3): replace each `<img src="assets/shot-*.png">` — keep the markers.

The small SVG/canvas diagrams (How It Plays, before/after ping) are hand-made and
are meant to stay — they are diagrams, not the hero asset.

## Sections
Hero · The Hook (before/after ping) · How It Plays (4 animated beats) ·
Feature Highlights (4) · Gameplay Strip · Play Now (embedded prototype) ·
About Munder Difflin · Footer.

## Notes
Semantic HTML, keyboard-playable, focus states, ARIA labels, responsive (touch
controls appear on coarse-pointer devices). No frameworks, no tracking, no network
calls beyond optional Google Fonts.
