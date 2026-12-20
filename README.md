# harbor-flight-game

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/harmbisso608-hub/harbor-flight-game/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/harmbisso608-hub/harbor-flight-game/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Harbor Flight** — a complete offline flight game in one static page. Chase view over a low-poly coast: sea and sailboats to the west, a lighthouse headland, a harbor town, green hills with wind turbines, and an inland runway. Thread 12 gold rings in order (dead-center passes pay 1500), then land on runway 36 for a graded finish (S/A/B/C) with centerline and time bonuses. Too fast, too steep, or off the strip and the harbor wins.

Full HUD: compass tape with heading, speed and altitude tapes, score, ring count, course timer, next-ring bearing and distance, throttle and vertical-speed readouts, artificial horizon, and a harbor chart minimap. Procedural engine hum and chimes via WebAudio; no assets, no network requests.

## Controls

- **Mouse** steer toward the pointer; hold button or **Space** to boost; wheel adjusts throttle
- **W/S** or **↑/↓** pitch · **A/D** or **←/→** bank and turn
- **Shift/Ctrl** throttle up/down · **P** pause · **M** mute · **R** restart

## Run it

Open `game/index.html` in desktop Chrome (any static server works too), or hand the entry in:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/hf-out node main.ts
```

That copies `game/` and `screenshots/` to the output directory and writes `dossier.json` there.
