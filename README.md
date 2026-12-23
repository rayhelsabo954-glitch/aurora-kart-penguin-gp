[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/rayhelsabo954-glitch/aurora-kart-penguin-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/rayhelsabo954-glitch/aurora-kart-penguin-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Built for the [make.fun bounty](https://make.fun/bounty/best-kart-racer-game-20261222-1600).

# Aurora Kart — Penguin Grand Prix

An original pseudo-3D kart racer in one self-contained HTML file. Eight penguin
drivers race 3 laps on an ice circuit under the northern lights.

## Play

Open `game/index.html` in a desktop browser (works offline, no network requests).

- **← → / A D** steer · **↑ / W** gas · **↓ / S** brake
- **SHIFT** drift (release for a drift boost) · **SPACE** use item
- **P** pause · **M** mute · **ENTER** start / race again
- Touch buttons appear on touch screens.

## Features

- Starting grid of 8 karts (you + 7 AI rivals with rubber-band catch-up)
- Curves, hills, start gantry, checkered finish line, aurora sky, snowfall
- Item boxes: Fish Boost, Snowball (slows the kart ahead), Ice Shield, Aurora Star
- Golden-fish pickups for mini-turbo, off-road snow slowdown, kart collisions
- Lap counter, live race position, minimap, speedometer, race timer, best lap
- Final-lap callout and a full 8-place results table at the finish
- WebAudio engine hum and jingles (starts on first key press)

## Layout

- `game/index.html` — the whole game (canvas, no libraries)
- `screenshots/` — real renders of the game (title/grid, racing, final lap, results)
- `main.ts` + `vendor/makefun-game.ts` — Node 22 entry program that hands in
  `game/`, `screenshots/` and the dossier

MIT licensed. All names, art and sounds are original.
