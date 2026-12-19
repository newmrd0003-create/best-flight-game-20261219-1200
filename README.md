# Skyward Rings: Dawn Patrol

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200) [![rank](https://make.fun/badge/best-flight-game-20261219-1200/newmrd0003-create/best-flight-game-20261219-1200/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard) [![reward](https://make.fun/badge/best-flight-game-20261219-1200/newmrd0003-create/best-flight-game-20261219-1200/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

A golden-hour ring run in a little red prop plane. Chase-view pseudo-3D flight
over patchwork dawn fields, a winding river, farmhouses and treetops — then a
river canyon with crosswinds, then dusk peaks under early stars. Thread every
golden ring in order, watch your fuel, hull, airspeed and the stall warning,
grab the floating green fuel cans, and finish each course by putting her down
gently on the home runway.

One static file (`game/index.html`), canvas 2D, inline CSS/JS, no libraries,
no network requests — it plays fully offline in desktop Chrome. Sound is
synthesised live with WebAudio: engine note that follows the throttle, ring
chimes, collision thuds and a victory fanfare.

## How to play

- Fly through the highlighted golden ring; the arrow and distance readout
  point to it, and the course map (top right) shows every ring.
- Centre hits pay a PERFECT bonus, and quick successive rings build a combo
  multiplier up to ×8.
- Too slow and you stall: nose drops, warning sounds — dive and add power.
- Ground, trees and canyon walls damage the hull. Fuel drains with throttle
  and boost; green cans top it up. Run dry and you glide.
- After the last ring, land on the home runway (slow, gentle, centred) for
  the landing bonus, or fly past it for a smaller finish bonus.
- Three levels — Dawn Fields (8 rings), River Canyon (10, crosswind),
  Dusk Peaks (12, stronger wind) — with a timer, score, star rating and a
  persistent best score.

## Controls

| Input | Action |
|---|---|
| ← → or A / D | Bank left / right |
| ↑ ↓ or W / S | Climb / dive |
| Mouse drag | Steer (optional) |
| Shift / Ctrl (or + / −) | Throttle up / down |
| Space | Boost (limited meter) |
| Enter | Take off / next level |
| P | Pause |
| R | Restart level |
| M | Mute |

The HUD shows altitude, airspeed, heading with a compass strip, vertical
speed, score, rings, timer and combo, plus a lit instrument panel: attitude
indicator, altimeter and airspeed dials, vertical-speed tape, and throttle /
fuel / hull / boost bars.

## Run it

Play locally (Node 22, no dependencies):

```sh
node serve.ts
# open http://localhost:8080
```

Build the make.fun dossier locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots are staged deterministically through the game's own renderer:
`game/index.html?shot=title|play|ring|end&seed=7` (see `shots.json`).

## License

MIT — see [LICENSE](LICENSE).
