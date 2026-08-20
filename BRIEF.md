# Echo Maze — Pitch Site Brief

## Objective
Build a single live webpage that pitches **Echo Maze** — a browser-based arcade game — to whoever lands on it. The site's job: get someone to understand the game in under 10 seconds and want to play it.

## Background
Echo Maze is a top-down maze game played almost entirely in the dark. The player has no map and no light — only a "ping" they can trigger to send out a sonar pulse that briefly reveals nearby walls and enemies before fading. No HUD, no map overlay — just memory built from brief flashes. Later levels add enemies only visible during a ping, turning navigation into memory + stealth + nerve. Short, tense, one-button arcade session — closer in spirit to Snake or Downwell than a long-form game.

## What the Site Needs to Do
Someone with zero context should land and, within seconds, understand: what the game is, what it feels like to play, and why it's interesting. The single most important asset is a short looping clip/GIF of an actual ping revealing a corridor and an enemy — that visual carries more of the pitch than any copy.

## Required Sections
1. **Hero** — Game title, a one-line hook, and the looping ping GIF/clip front and center.
2. **The Hook** — 2–3 sentences on what makes it different (playing blind, sonar navigation), ideally paired with a before/after ping visual.
3. **How It Plays** — Core loop in 3–4 short beats: ping → remember → move → survive. Small animated diagrams over paragraphs.
4. **Feature Highlights** — from the feature list below; one line + one supporting visual each.
5. **Screenshots / Gameplay Strip** — a row/grid of moments: the dark maze, a ping flash mid-reveal, an enemy encounter.
6. **Studio Blurb** — short "About Munder Difflin" section — dry, deadpan corporate humor welcome HERE SPECIFICALLY (see Tone).
7. **Call to Action** — "Play Now," with the actual playable build embedded directly on the page (not a signup form). Confirmed — build for an embedded build from the start.

## Feature List (for section 4)
- No map, no light, no HUD — navigation runs entirely on memory built from brief sonar flashes.
- Escalating tension — later levels add enemies invisible until pinged, so every pulse is a risk/reward call.
- One-button design — a single "ping" input, instantly playable, built for quick sessions.
- Fully offline — one self-contained build, no network dependency, classic arcade-cabinet feel.

## Visual & Audio Direction
Near-black background, thin glowing wall lines that flash in and fade with each ping, minimal glyphs for player and exit. Cool blues/greens, soft bloom on the ping ring. If audio is included (e.g. embedded clip), each ping's "blip" should read as distinct depending on what it detects — wall, open space, or enemy.

## Tone of Voice (two registers, kept separate)
- **Game copy** (hero, hook, how it plays, features): spare and confident, mirroring the game's minimalism. Short sentences, few adjectives.
- **Studio blurb only**: dry, deadpan corporate humor is fine — Munder Difflin is a paper company making a video game; that gag lives in that one section without leaking into how the game itself is described.

## Technical Notes
The game itself is a self-contained, offline-capable HTML/JS build — embedding a playable version means it drops in as a single file with no external calls. The site works as a single page; no backend needed unless doing an email signup for the CTA (not needed — CTA is embedded play).

## Confirmed Details
- CTA: "Play Now," embedded playable build on the page — no signup flow.
- Gameplay clip / hero visual: the human is creating this themselves — build the hero and screenshots sections to DROP IT IN once ready; do NOT source or produce it.
- Timeline: no fixed deadline; steady pace, launch when the pitch is ready.

## God's build decisions (added by orchestrator)
- Playable build: **Andy builds a minimal, genuinely playable Echo Maze prototype** (self-contained HTML/JS canvas) and embeds it in the Play Now section.
- Hero + screenshots: placeholders that the human's own clip/screens drop into later (correct aspect ratio, obvious swap points) — do NOT fabricate the hero clip.
