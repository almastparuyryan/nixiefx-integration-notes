# Review portable particle effects before export

Portability should be explicit rather than assumed. Before approving an effect for more than one renderer, review:

- emitter shapes and coordinate space;
- curves, gradients, trails, and flipbooks;
- texture, mesh, and material providers;
- depth and blend-mode assumptions;
- renderer-specific approximations;
- the exported support report for every target backend.

Mark unsupported features as blocked instead of silently changing their appearance. Partial support should document the exact approximation so visual review has a stable expectation.

The [NixieFX runtime documentation](https://nixiefx.com/vfx-runtime-docs/) compares the shared particle model and the Three.js- and PixiJS-specific capabilities.
