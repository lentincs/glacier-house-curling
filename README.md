# Glacier House — Championship Curling

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/lentincs/glacier-house-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/lentincs/glacier-house-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

An original, complete curling game that plays offline in a desktop browser
from static files — entered in make.fun's
[Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125)
bounty. No dependencies, no network requests: open `game/index.html` and play,
or serve the folder with `node serve.ts` and open http://localhost:8080.

## The match

Four ends, four stones per side per end, against a CPU skip. The hammer
(last stone) goes to the side that did not score; a blank end keeps it.
Hog-line and back-line stones come off, and only stones in the house can
score — one point for every stone closer to the button than the opponent's
best. End, hammer and score stay on screen throughout.

## Controls (keyboard + mouse)

- **Aim** with the mouse — the dotted line previews the curl and the
  ghost stone shows where it stops
- **A / D** choose in-turn or out-turn, **Q / E** fine aim
- **Hold and release** the mouse (or Space) to set weight; the white tick
  on the power meter marks button weight
- **Sweep** by holding mouse / Space while your stone slides: sweeping
  cuts friction, holds the line, carries the stone farther — and leaves a
  visible brush trail on the ice
- **R** restart, **M** mute

Three levels: Club Night, Championship, World Final.

## How it works

`game/index.html` is the whole game (canvas 2D + synthesized WebAudio, no
libraries). Physics: ice friction, rotation-driven curl that grows as the
stone slows, near-elastic stone collisions, and sweeping that lowers
friction and straightens the line. The CPU skip reads the house — takeouts
on shot stones, guards when ahead, centre guard without hammer, draws to
the button — with aim error by level. `main.ts` (Node 22, standard library
only) copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun library in `vendor/`.

Screenshot scenes are deterministic real renders:
`game/index.html?shot=aim|slide|house|score&seed=7`.

MIT licensed — see `LICENSE`.
