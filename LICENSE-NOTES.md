# Character model licences — read before shipping or monetising

Checked 19 Dec 2026. This file records what each character file in this repo is and what its
terms allow, because the models do **not** come with the repo's own licence.

## killer.glb — Ready Player Me avatar

- The file's own metadata says `generator: "Ready Player Me"`, `copyright: "Ready Player Me"`.
  It carries no licence field of its own.
- Source: `examples/models/gltf/readyplayer.me.glb` in the three.js repository. three.js ships it
  as a demo asset and attaches **no per-file licence note**; the repository's MIT licence covers
  the library code, not the models.
- Ready Player Me's own terms (https://docs.readyplayer.me/ready-player-me/support/terms-of-use):
  avatars created with their Avatar Creator are available under a **Creative Commons 4.0**
  licence for **non-commercial use**. Commercial use in an app or game requires signing up as a
  (free) Ready Player Me developer.
- What that means here:
  - **Non-commercial:** satisfied while the game is free and unmonetised. Shipping it in the free
    browser build is allowed.
  - **Attribution:** required. Credit line we owe:
    `Avatar by Ready Player Me (readyplayer.me), used under CC BY-NC 4.0.`
  - **Share-alike:** reaches the model file and any modified version of it, not the game's code.
    Bundling the model inside the game does not relicense the engine or the rest of the project.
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
2. Ship the attribution line above wherever credits are shown.
3. Never publish these files as a downloadable model pack.
