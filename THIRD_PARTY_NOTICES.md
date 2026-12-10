# Third-party notices

The source code of Palm Blasters is licensed under the MIT License; see
[LICENSE](LICENSE). The assets below are included under their respective terms.

## Original project assets

The following assets were created for the original 2013 project by **Richard
Armuelles** and are licensed under the MIT License as part of this repository:

- 6×8 bitmap font in `src/game/font.ts`.
- Alien sprites in `src/game/invaders.ts`.
- Original sound effects in `public/assets/audio/coin.ogg`.

## Music

The following tracks are by **Kevin MacLeod** and are licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).
Full attribution is provided in [MUSIC.md](MUSIC.md).

- `8bit-dungeon-level.mp3` — "8bit Dungeon Level"
- `electrodoodle.mp3` — "Electrodoodle"
- `voxel-revolution.mp3` — "Voxel Revolution"

Source: <https://incompetech.com/music/royalty-free/music.html>

## MediaPipe hand-tracking assets

- `hand_landmarker.task` — Hand Landmarker model.
- `wasm/` — MediaPipe Tasks Vision WebAssembly runtime.

Copyright Google LLC. Licensed under the
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

Sources:

- <https://github.com/google-ai-edge/mediapipe>
- <https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task>

The runtime is pinned to `@mediapipe/tasks-vision` 0.10.21 because later
versions include usage telemetry without an opt-out API.

## Fonts

- **8BIT WONDER** (`8-bit-wonder.ttf`) — Copyright 2001 Joiro Hatgaya. The
  embedded font metadata states: "Freeware, but look at readme file." No
  separate readme was present in the legacy project.
- **Atari Classic Chunky** (`atari.ttf`) — Third-party font from the legacy
  project. Its embedded metadata does not include license terms.

These fonts are not covered by the MIT license. Their redistribution terms
should be verified with their respective authors before treating them as
open-source assets. If that is not possible, replace them with fonts under an
explicit open license such as the SIL Open Font License.
