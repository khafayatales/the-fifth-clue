# Character model licences — read before shipping or monetising

Checked 19 Dec 2026. This file records what each character file in this repo is and what its
terms allow, because the models do **not** come with the repo's own licence.

## killer.glb — Ready Player Me avatar

- The file's own metadata says `generator: "Ready Player Me"`, `copyright: "Ready Player Me"`.
  It carries no licence field of its own.
- Source: `examples/models/gltf/readyplayer.me.glb` in the three.js repository. three.js ships it
  as a demo asset and attaches **no per-file licence note**; the repository's MIT licence covers
  the library code, not the models.
- Ready Player Me's own terms say avatars created with their Avatar Creator are under the
  **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence
  (CC BY-NC-SA 4.0)**, for non-commercial use.
  Source: https://docs.readyplayer.me/ready-player-me/faq (checked 19 Dec 2026).
  Licence deed: https://creativecommons.org/licenses/by-nc-sa/4.0/
- Correction: earlier versions of this file, and the itch page, said "CC BY-NC 4.0". That was
  wrong and understated the terms, because ShareAlike is part of the licence. Fixed 19 Dec 2026.
- What that means here:
  - **Non-commercial:** satisfied while the game is free and unmonetised. Shipping it in the free
    browser build is allowed. Selling it, or putting it behind a paywall, is not.
  - **Attribution:** required. Credit line we owe:
    `Avatar by Ready Player Me (readyplayer.me), used under CC BY-NC-SA 4.0.`
  - **ShareAlike:** `killer.glb` is distributed under CC BY-NC-SA 4.0, including our changes to it
    (near-black outfit, hat, red rose). Anyone who redistributes or adapts that model has to
    release their version under the same licence, and the model's source is this file in this
    repo. The licence reaches the model file and modified versions of it only: it does not cover
    the game's code, the level geometry, the audio, or the other character files, and it does not
    relicense the rest of the project.
  - **Commercial:** blocked until we register as a Ready Player Me developer. Do not sell, package
    for a paid itch.io release, or put behind a paywall while this file is in the build.

## victim.glb — Mixamo "Michelle"

- Source: `examples/models/gltf/Michelle.glb` in the three.js repository. Authored by Mixamo
  (Adobe); three.js attaches no separate licence note.
- Adobe Mixamo terms allow royalty-free use of characters and animations inside a project,
  personal or commercial, but not redistribution of the files as a standalone asset library.
- Attribution is not required, but crediting Mixamo is good practice.

## clips.glb — Mixamo "Vanguard" (Idle / Walk / Run)

- Same terms as `victim.glb`: Mixamo-authored character and animations, usable inside the project,
  not redistributable as an asset pack.

## Rules that follow

1. Keep the game free while `killer.glb` is in it, or register with Ready Player Me first.
2. Ship the attribution line above wherever credits are shown. The exact line is
   `Avatar by Ready Player Me (readyplayer.me), used under CC BY-NC-SA 4.0.` with the licence
   named as CC BY-NC-SA 4.0, never as CC BY-NC 4.0.
3. Never publish these files as a downloadable model pack.
