# NixieFX integration notes

## Inspect an impact spark export in both backends

AI disclosure: this synthetic recipe was prepared with AI and checked in the pinned runtimes. It does not claim production performance or identical pixels.

The `portable-impact` example uses one exported definition in PixiJS 8.19.0 and Three.js 0.185.1 through `nixie-fx` 0.1.17. A single burst emits 28 unlit billboards from a small XY box. Lifetime is 0.6 seconds; Z velocity is zero. The host supplies the impact position. Collision detection is outside this recipe.

1. Install the pinned dependencies and run `node prepare-effects.mjs`.
2. Load the exported manifest and compiled files with `loadVfxExportBundle`, requiring `portable-impact` for the backend being used.
3. Create the effect with seed 73. In the demo, choose the 0.2-second sample to compare the same age.
4. Inspect both rendered views, then sample 1.2 seconds and dispose the scene.

Both rendered backends reported 28 active and visible particles at 0.2 seconds, without missing asset references or unsupported-feature entries. The numeric Three.js check found zero active particles at 1.2 seconds. The demo uses 80 pixels per unit with an upward Y axis in PixiJS; its host position accounts for that axis choice. Three.js uses a perspective camera. Those choices explain why apparent size and orientation can differ despite one shared effect definition.

The portable subset avoids meshes, lights, collision, flipbooks, trails and custom materials. Preview bloom is absent. Three.js depth-buffer behavior is not promised by PixiJS draw ordering. Consult the [particle editor for PixiJS and Three.js](https://nixiefx.com/pixijs-particle-effects/) reference before adding modules, and recheck the export support reports after every change.


[Run the impact demo](https://almastparuyryan.github.io/day11.html?mode=impact) · [Download the source](https://almastparuyryan.github.io/day11-source.zip) · [Almast's notes](https://almastparuyryan.github.io/).
