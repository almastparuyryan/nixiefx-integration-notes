# A stable Three.js particle frame loop

Particle systems are easiest to reason about when every subsystem uses seconds and the effect runtime advances exactly once per host frame.

```js
const clock = new THREE.Clock();

function frame() {
  const deltaSeconds = Math.min(clock.getDelta(), 0.1);
  vfx.update(deltaSeconds);
  renderer.render(scene, camera);
  requestAnimationFrame(frame);
}

requestAnimationFrame(frame);
```

Clamping the delta prevents a restored browser tab from producing a single enormous simulation step. Updating once per frame also avoids double-aging particles when scene and renderer code both try to own timing.

The [NixieFX Three.js runtime guide](https://nixiefx.com/threejs-runtime/) documents the full renderer lifecycle, bundle loading, providers, and teardown rules.
