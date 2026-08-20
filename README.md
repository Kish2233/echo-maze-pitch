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
- **Ping** — `Space`, click/tap the canvas, or the on-screen `◉ PING` button.
- **Move** — arrow keys or `WASD`, or the on-screen D-pad.
- **Restart** — `R` or the ↻ button. **Sound** — toggle in the game top bar.
- **Win** — reach the green exit. **Lose** — get touched by an enemy.
- Enemies are **only visible during a ping** and hunt you between pulses (level 2).
- 2 hand-generated levels (level 2 is larger and has enemies). WebAudio "blip" on
  each ping, distinct when an enemy is near. Respects `prefers-reduced-motion`.

## Drop-in placeholders for the human's real assets
The hero clip and the three screenshots are **placeholders** at the correct aspect
ratios — search `index.html` for `DROP-IN PLACEHOLDER` / `DROP-IN PLACEHOLDERS`:
- **Hero** (16:9): swap the placeholder `<div>` for a `<video autoplay muted loop>`
  or a GIF `<img>` — commented snippet is right there.
- **Screenshots** (4:3 ×3): swap each placeholder `<div>` for an `<img>`.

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
