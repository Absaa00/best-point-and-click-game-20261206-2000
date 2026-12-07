# Mira and the Storm Lantern — 9 Hotspots, 14 Clues, 3 Puzzles, 1 Lit Lantern

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/Absaa00/best-point-and-click-game-20261206-2000/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/Absaa00/best-point-and-click-game-20261206-2000/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

A complete original point-and-click adventure game, built for the
[make.fun competition "Make the best point and click game"](https://make.fun/bounty/best-point-and-click-game-20261206-2000).

## The game in one vivid sentence

A lighthouse keeper's daughter has one stormy night to relight the beacon:
find the brass key, open the sea chest, and light the lantern before the
three ships waiting offshore run out of sea.

## What is inside

- **9 hotspots** — brass lantern, locked sea chest, portrait of Keeper Elias,
  storm window, bookshelf with logbook, worn rug, ship in a bottle, desk
  drawer, and Mira herself. Every hotspot answers with its own dialogue line.
- **22 dialogue lines (14 tracked clues)** — clues, warnings, and one promise kept.
- **5 inventory items** — Oil Can, Compass, Brass Key, Flint, Spare Lens.
- **3 puzzles in one chain** — lift the rug for the key, unlock the chest for
  flint and lens, oil the lantern and strike the flint to light the beacon.
- **3 objectives** tracked live, plus time, steps, and clues found (x/14).
- **Painted scene, painted in code** — storm window with lightning, rain on
  glass, three ships riding the swell, all drawn on one canvas. No copied
  images, no external assets, no network requests.
- **Procedural sound** — WebAudio clicks, unlock, thunder, and a win chime.
  No audio files. Press M to mute.

## How to play

Open `game/index.html` in desktop Chrome. Click a hotspot to examine it.
Click an inventory item, then click a hotspot, to use it.

Keyboard: `1–5` select inventory, `Tab` cycles hotspots, `Enter` activates,
`Esc` deselects, `R` restarts, `M` mutes.

## How to run the program

```sh
node main.ts
```

This regenerates `game/index.html` and `dossier.json` deterministically
(seeded RNG, no network). The game itself is static: open
`game/index.html` directly in a browser, no server needed.

## Files

- `main.ts` — the program (Node 22) that generates the game and the dossier
- `game/index.html` — the playable game
- `screenshots/` — 4 real renders of the game's own code (start, dialogue,
  inventory, win)
- `dossier.json` — full outline: hotspots, puzzle chain, dialogue, controls
- `vendor/makefun-game.ts` — copied from the kit unchanged
- `LICENSE` — MIT

## License

MIT — see `LICENSE` (SPDX-License-Identifier: MIT).
