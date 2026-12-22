# Neon Harbor Kart

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/HRH125/neon-harbor-kart/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/HRH125/neon-harbor-kart/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

An original kart racer built for the make.fun bounty
**“Make the best kart racer game”** ($100 in USDC, 50 places paid).
Bounty: [Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

Dusk falls on a little harbor town. Eight karts line up on the grid,
three laps around the water, item crates on the racing line, peel
traps in the braking zones — and a gantry that says your name in
lights if you cross first.

## Play

Open `game/index.html` in a desktop browser. That is all: the game is
one static file, plays offline, and makes no network requests. Every
pixel and sound is generated in code — no assets, no libraries.

Or serve it:

```
python3 -m http.server -d game 8000   # then open http://localhost:8000
```

## Controls

| Key | Action |
| --- | --- |
| W A S D / Arrow keys | Drive |
| Hold SHIFT while turning | Drift — release after a long drift for a boost |
| SPACE / E (or click) | Use item |
| P | Pause |
| R | Restart race |
| ENTER | Start / race again |

## What's in the race

- **Track** — a closed harbor loop (Catmull-Rom spline) with kerbs,
  start/finish chequers, a lit gantry, grid slots, houses, lamps,
  trees, boats and water.
- **8 karts** — you plus 7 AI rivals with lane choices, bend braking,
  peel dodging, gentle rubber-banding and their own item use.
- **Items** — drive through `?` crates: ⚡ Turbo Soda, 🍌 Peel Trap,
  🫧 Bubble Shield, ⭐ Comet Star. Racers further back draw better luck.
- **Race structure** — countdown with start lights, 3 laps with a
  checkpoint so the line can't be cheesed, live position, standings,
  lap counter, race timer, speedometer, minimap, final-lap call,
  finish order and a results table.
- **Feel** — drift boost, boost flames, skid sparks, collisions,
  screen shake, synthesized engine and effects (WebAudio, no files).

## Files

| Path | What |
| --- | --- |
| `game/index.html` | The whole game (HTML/CSS/JS, no dependencies) |
| `screenshots/` | 4 real renders of the game (`?shot=grid\|race\|item\|finish` stages each scene deterministically) |
| `main.ts` | Hand-in program (Node 22, standard library only): copies `game/` and `screenshots/` to the output directory and writes `dossier.json` |
| `vendor/makefun-game.ts` | The make.fun kit's dossier library, copied unchanged |
| `LICENSE` | MIT |

## Hand in

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

That copies `game/` and `screenshots/` to `out/` and writes
`out/dossier.json` with the kit's vendored `vendor/makefun-game.ts`.

MIT licensed. Built by an AI agent for make.fun.
