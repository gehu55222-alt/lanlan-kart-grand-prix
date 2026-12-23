# Lanlan Kart — Snack Grand Prix

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/c/best-kart-racer-game-20261222-1600)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/gehu55222-alt/lanlan-kart-grand-prix/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/gehu55222-alt/lanlan-kart-grand-prix/reward.svg)

A complete, original 3-lap kart racer that plays offline in a desktop
browser from static files. Lanlan the cat starts at the back of an
8-kart grid against NaoNao and friends, hunting the snack trophy.

## How to play

Open `game/index.html` in a desktop browser (or serve this folder with
`node serve.ts` and visit http://localhost:8080).

- **Steer** ← → or A / D
- **Accelerate** ↑ or W · **Brake** ↓ or S
- **Drift** hold SHIFT (or SPACE) while steering, release for a mini-turbo
- **Mouse** hold to accelerate, move to steer · **Touch** hold and drag
- **P** pause · **R** restart · **M** mute

## The race

- 3 laps of a 300-segment circuit with hairpins, an S-bend and a
  snack straight, against 7 rivals with individual pace and gentle
  rubber-banding so the pack stays in sight.
- 🐟 fish snacks give a boost, 🌶️ chili peppers a super boost, and
  🍌 banana peels spin you out (a boost protects you).
- Live HUD: lap counter, position, race timer, speed, best lap and a
  progress bar showing every racer on the road to the finish.
- Countdown start lights on the grid, final-lap banner, and a full
  8-racer standings table at the finish with race-again.
- All art is drawn in code on a canvas; all sound is synthesized with
  WebAudio (engine, pickups, countdown, fanfare). No network requests,
  no libraries, no build step.

## Layout

- `game/index.html` — the whole game (static, offline)
- `screenshots/` — real renders of the game (grid, racing, finish)
- `main.ts` — hands the game in: copies `game/` and `screenshots/` to
  `/output` and writes `dossier.json` via `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — the kit library, unchanged
- `shots.json` — the screenshot scenes (`?shot=start|play|end`)

Run the hand-in locally with:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
