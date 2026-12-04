# Trails from Zero on Peanuts Native

Notes for bringing up The Legend of Heroes: Trails from Zero (Switch 1, NIS America) in
[Peanuts Native](https://github.com/igawa6/peanuts-native).

This repo holds notes and a copy of the hand-written profile files. It never holds game files, keys, firmware,
`.nup` files, packs, APKs, shader tables built from the game, or logs.

## Status

- Survey: done. See [notes/01-survey.md](notes/01-survey.md).
- Bring-up: plays on the AYN Thor at 60 fps on Turnip and on the system driver, after two fixes. See [notes/02-bring-up.md](notes/02-bring-up.md).
- Upstream: branch [`zero-dev`](https://github.com/ydorb-design/peanuts-native/tree/zero-dev); PR to `dev`: [igawa6/peanuts-native#1691](https://github.com/igawa6/peanuts-native/pull/1691) (opened 2026-12-04).

## Game

| | |
|---|---|
| Title ID | `01001920156C2000` |
| Update | `01001920156C2800`, version 458752 |
| main build ID | `98e40ed2f1636e1012850145fda41100` |
| SDK | 22.2.8 |
| Graphics | Direct3D 11 through DXVK 1.9.1, on Vulkan |

## Files here

- [profile/game-keys.tsv](profile/game-keys.tsv): a copy of `dm/games/01001920156C2000/game.tsv`.
- [profile/README.md](profile/README.md): the game note for `dm/games/01001920156C2000/README.md`.
