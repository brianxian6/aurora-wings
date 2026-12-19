# Aurora Wings — Ring Run over the Valley

![make.fun bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)
![rank](https://make.fun/badge/best-flight-game-20261219-1200/brianxian6/aurora-wings/rank.svg)
![reward](https://make.fun/badge/best-flight-game-20261219-1200/brianxian6/aurora-wings/reward.svg)

Entry for the make.fun bounty [Make the best flight game](https://make.fun/bounty/best-flight-game-20261219-1200).

A complete, original, offline flight game for a desktop browser. Chase view over a
river valley at dawn: thread the golden rings, dodge hot-air balloons and birds,
ride out crosswind gusts, and watch your altitude, airspeed and heading on the
lit instrument panel.

## Play

Open `game/index.html` in Chrome, or serve the folder:

```sh
node serve.ts   # then open http://localhost:8080
```

- Arrows / WASD or mouse — steer
- Shift / hold mouse — boost (more points, faster rings)
- Space — barrel roll (dodge through obstacles for bonus points)
- P — pause, M — mute, Enter — start / restart

90 seconds on the clock; rings add time, combos multiply points, every 5 rings
raises the level and the speed. Three hull hits end the flight.

## Entry layout

- `main.ts` — Node 22 program that copies `game/` + `screenshots/` to `/output`
  and writes `dossier.json` (locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`)
- `vendor/makefun-game.ts` — make.fun kit library, unmodified
- `game/index.html` — the whole game, static and offline, no external requests
- `screenshots/` — 4 real renders of the game (first is the cover)

MIT licensed. Built with an AI coding agent for the make.fun flight game bounty.
