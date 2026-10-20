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


## Validate an export bundle before creating particles

For backend compatible particle effects, verify the compiled export before passing an effect to a renderer. This example pins `nixie-fx` 0.1.17 and uses the loader from the [NixieFX documentation](https://nixiefx.com/vfx-runtime-docs/). The fixture contains four synthetic effects and does not require external textures.

1. Download [the fixture source](./day15-source.zip), extract it, and run `npm ci` in the extracted folder.
2. Run `npm run verify` to regenerate the valid and invalid input fixtures from the actual exported project.
3. Run the validator against each input:

```sh
node validate-bundle.mjs fixtures/valid/input.json
# Observed: ACCEPT: 4 effects

node validate-bundle.mjs fixtures/invalid/input.json
# Observed: REJECT: Official VFX export is missing effects/lifecycle.json.
# Invalid fixture exits with status 1.
```

Both inputs contain the same manifest. The invalid fixture omits the compiled lifecycle effect from `effectsByPath`. The validator requests backend `three3d` and requires the `lifecycle` effect, so it rejects that incomplete bundle before renderer construction. These are actual local validation results, not proposed output.

Passing structural validation does not prove GPU behavior or the availability of every deployed asset. This fixture has no texture files to enumerate. A production bundle with file assets needs its own deployment inventory and providers. Backend support also has semantic limits: the Three.js depth setting in these examples becomes 2.5D ordering behavior in PixiJS. The portable lifecycle export validates for both backends, while the host adapts their different control APIs.

AI assisted this README section for NixieFX-related marketing. The example is synthetic and makes no device-performance or identical-pixel claim.


[Run the lifecycle lab](https://almastparuyryan.github.io/day15.html?mode=lifecycle) · [Almast’s notes](https://almastparuyryan.github.io/).
