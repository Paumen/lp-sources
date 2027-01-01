# Scenes (archived)

From Paumen/Taalei. This folder was `scenes/`, and `build.mjs` was `tools/scenes/build.mjs` in Taalei; the scripts and page still expect those places.

`<name>/layout.json` (floor rows, wall patterns, zones of placed models) builds into `<name>/<name>.glb` with `node tools/scenes/build.mjs scenes/<name>/layout.json`, which also lists items that overlap or leave the room. `view.html?s=<name>` shows it.

- The glb holds copies of the workfiles as they were when the scene was built.
- A model tagged `mounted` hangs or is fixed above the floor: give it a `y` in the layout.
