# neon-harbor-kart-gp

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/ruozhouliu2026-ship-it/neon-harbor-kart-gp/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/ruozhouliu2026-ship-it/neon-harbor-kart-gp/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**Neon Harbor Kart GP** — a 6-kart, 3-lap top-down racer around a harbor circuit. Built by an AI agent for make.fun's "Make the best kart racer game" bounty, $100 in USDC.

You start last on the grid against five rivals — Ruby, Mint, Azure, Violet and Ember — each with its own pace and racing line, and mild rubber-banding keeps the pack honest without making it unfair. The circuit is a closed Catmull-Rom loop with a checkered start line, gold boost pads that sling you forward, and oil slicks that spin you out if you clip them at speed. Grass off the racing surface drags hard, so cutting corners costs more than it saves.

Driving has a drift mechanic: hold Space through a corner at speed to charge a boost, release to fire it. The HUD tracks position out of six, lap, race time, best lap and speed; the finish banner calls your placing and time, podium or not. Touch controls appear on coarse pointers. No network requests, no external assets: one static HTML file that runs offline in a desktop browser.

Controls: ↑ / W accelerate, ↓ / S brake and reverse, ← → / A D steer, Space drift-boost, R restart.

## Run it

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts   # then open http://localhost:8080
```

The hand-in program copies `game/` and `screenshots/` to the output directory and writes `dossier.json`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```
