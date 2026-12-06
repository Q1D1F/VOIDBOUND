# VOIDBOUND — Chart the Shattered Expanse

A complete space exploration game built for make.fun's **"Make the best space exploration
game"** bounty (`best-space-exploration-game-20261204-1200`, $175 USDC over 50 places,
entries close 2026-12-07T12:00Z). Plain static files, no build step, no network requests:
it plays offline in a desktop browser from its own files.

## The game

Twelve worlds drift uncharted beyond the Farpoint Relay, and three ancient beacons sleep
on three of them. You fly the survey ship **SV Kestrel**: chart every world, recover the
beacons, and bring the map home to Kestrel Dock. Fuel is the leash — thrust burns it,
stations trade data for more, and a gas giant's rim can be skimmed for free volatiles.

- **Fly** — WASD / arrow keys; click the star map to set an autopilot course, click a
  planet to select it and fly there.
- **Scan** — enter a planet's dashed survey ring and press **E**; hold position 3 s.
  A survey pays data (and samples), writes a discovery to the expedition log, and
  sometimes costs hull. Ruin and ice worlds hide the three ancient beacons.
- **Dock** — press **E** at a station to trade 10 data for +30 fuel (or +25 hull once
  the tanks are full). Dock at Kestrel Dock with all 12 worlds charted and all 3
  beacons aboard to file the survey and win.
- **Salvage** — derelicts pay out data; press **E** alongside.
- **Hazards** — asteroid fields chew the hull, ion storms push and burn, and running
  dry adrift ends the run, as does losing the hull.
- **P** pause · **H** help · **M** mute · **R** new survey (new seed). Sound is
  synthesised with WebAudio; there are no audio or image files.

The star map, yields and events all derive from one seed (`?seed=N`, default 20261204),
so a seed always builds the same Expanse.

## Run it

```sh
node serve.ts            # serves game/ at http://localhost:8080 (Node 22.18+)
```

Then open the page in a desktop browser. Screenshot scenes used for `screenshots/` are
staged deterministically via `?shot=survey|planet|title|finale&seed=20261204`
(see `shots.json` and `game/src/shots.js`); each scene is built through the game's own
rules, so the screenshots are honest renders of its own code.

## Layout (make.fun entry format)

- `main.ts` — the hand-in program: copies `game/` and `screenshots/` to `/output` and
  writes `/output/dossier.json` with `buildDossier` (`MAKEFUN_OUTPUT_DIR=out node main.ts`
  outside the grader).
- `vendor/makefun-game.ts` — the kit's library, copied unchanged as required.
- `game/` — the playable game: `index.html` plus ES modules under `game/src/`
  (`config`, `random`, `world`, `input`, `audio`, `render`, `shots`, `main`).
- `screenshots/` — 4 JPEGs, 1280×720, each under 256 KiB; the first by name is the cover.
- `serve.ts`, `shots.json`, `LICENSE` (MIT).

## Status

Built and self-tested locally (headless Chromium: title → launch → flight → fuel burn →
scan → chart → log → pause/resume → click autopilot, zero page errors; `main.ts` run
twice produces byte-identical output). **Not submitted** — submission still needs a
make.fun account with a linked Solana wallet, a public GitHub repo (or signed source
bundle via the kit CLI), and the AI-session transcript bundle.
