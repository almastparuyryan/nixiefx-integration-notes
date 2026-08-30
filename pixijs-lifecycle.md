# PixiJS particle lifecycle checklist

A small lifecycle checklist prevents most integration leaks:

1. Preload textures before creating emitters.
2. Attach the particle renderer to the intended parent container.
3. Pass ticker time in seconds, not milliseconds.
4. Stop creating particles when the owning screen closes.
5. Destroy effect instances before releasing renderer-owned resources.

Keep host-owned textures under host control. This makes scene changes predictable and avoids disposing assets that another screen still uses.

For a complete authoring and integration walkthrough, see the [NixieFX PixiJS particle-effects guide](https://nixiefx.com/pixijs-particle-effects/).
