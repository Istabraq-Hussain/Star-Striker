# Star Striker — Vertical Shoot-'em-Up

An original arcade-style vertical scrolling shooter that runs in any modern browser.
Zero dependencies, zero build step — plain HTML5 Canvas + WebAudio.

## Run it

Open `index.html` directly in a browser (works from `file://`, fully offline), or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

| Key | Action |
| --- | --- |
| Arrows / WASD | Move |
| Space (hold) | Fire |
| Shift (hold) | Focus mode — slow movement, shows your tiny hitbox, slows the whole world to 45%; drains the FOCUS bar (refills when not used, locks at 0 until refilled) |
| X | Bomb (clears enemy bullets, damages everything on screen) |
| P or Esc (or click the ❚❚ button top-right) | Pause / resume |
| M | Toggle sound |
| Enter | Start / retry |
| 1–9 (title screen) or `?level=N` in the URL | Start directly at level N (e.g. `?level=3` for the military-plating ground) |

### Touch controls (smartphones / tablets)

On touch devices the game shows on-screen controls automatically (the canvas scales to fill the phone screen):

| Control | Action |
| --- | --- |
| Drag anywhere on the screen | Move (floating virtual stick appears where you touch) |
| FIRE button (hold, bottom-right) | Fire |
| FOCUS button (hold, right side) | Focus mode (same draining FOCUS bar as Shift) |
| BOMB button | Bomb |
| ❚❚ button (top-right) | Pause / resume |
| ♪ button (top-left) | Toggle sound (same as M) |
| Tap the screen / START button | Start / retry / next level (LV 2 / LV 3 buttons on the title screen) |

> Sound note: browsers only allow audio after the first tap/keypress, so the game unlocks sound on your first tap (the START tap). Sound effects + music are on by default; toggle with ♪ / M.

## Features

- Parallax starfield, screen shake, particle explosions
- 9 enemy types in rotating wave formations that scale with wave number: drone, weaver, tank, gunner, scout (organic creature remixed from `scout_top_teal.png`), plus raider/stalker/brute/phantom — kitbashed from Ship2/4/5/6.png (front/mid/rear sections recombined), rotated 90° to face the player, and recolored
- Boss every 5th wave: 5 rotating patterns (radial, aimed spread, spiral, double bloom rings, sine wave), drone summons, HP bar; killing the boss shows a LEVEL CLEAR screen and Enter starts the next (harder) level. Level 1 boss is the star; from level 2 the boss is your sprite ship (one big boss only) with a small animated engine flame (6 flicker frames from your PixelLab set) that **rotates to face the player**
- Limited focus meter: drains while focusing, regenerates otherwise
- Asteroid obstacles (from `asteroids.png`, 8 variants) drift in fast from level 2 onward (5+ per wave, scaling with level) — shoot them or dodge; they never shoot back
- From **level 3** you fly over a ground surface made of your PixelLab tileset PNGs (`bg0–4.png`, full sheets scaled to screen width, scrolling with wrap): level 3 is the **planet-with-colonies sheet** (`bg0.png`), then military machinery, reference terrain, shimmering water, water/wood — the surface **rotates to the next image every time a level ends** (LEVEL CLEAR → next level)
- Weapon power-ups up to a 4-level spread, bombs, rare 1UP drops
- Tiny 3px hitbox (focus mode reveals it) — classic bullet-hell feel
- Pixel-art sprite player ship (purple & yellow, Moroccan-style wings) with left/right banking poses while moving, sprite enemies in 4 distinct colors, and sprite bullets (bolt / missile / enemy orb), with vector fallback if images aren't loaded
- Synthesized sound effects and a chiptune bass loop via WebAudio (no audio files)
- Persistent hi-score via `localStorage`
- Title / pause / game-over screens, arcade cabinet styling with CRT scanlines

## Files

- `index.html` — page shell with the canvas
- `style.css` — arcade cabinet + scanline styling
- `game.js` — the entire game (also loadable in Node for testing: `require('./game.js')`)
- `test/smoke.js` — headless smoke test that stubs the browser APIs and plays the game programmatically
- `assets/sprites/` — pixel-art sprites remixed from source sheets, loaded at runtime with the built-in vector drawing as fallback: player ship (center pose with Moroccan-style purple/yellow wings, plus left/right banking poses used while moving), 4 enemy ships in distinct colors, scout enemy, bolt/missile/blast weapons, pink enemy orb
- `README.md` — this file

## Tests

```sh
node test/smoke.js
```

Covers: title → play transition, movement, firing, wave progression, enemy bullets,
bomb, pause/resume, boss spawn on wave 5 with bullet patterns, boss kill, game over,
hi-score persistence across sessions, restart, plus a 6000-frame random-input soak run.
