# Flappy Bird Architecture

## State Model

All mutable game state lives in a single plain object. Never use global
variables — keep everything on `state` so a reset is a simple reassignment.

```js
function makeState() {
  return {
    bird: {
      x: 80, // fixed horizontal position (px from left edge)
      y: 240, // vertical position (px from top)
      vy: 0, // vertical velocity (px/frame, positive = down)
    },
    pipes: [], // array of pipe descriptors (see below)
    score: 0, // integer, increments each time bird clears a pipe pair
    phase: "waiting", // "waiting" | "playing" | "dead"
    frameId: null, // rAF handle used for cancellation on restart
    frameCount: 0, // monotonic frame counter for pipe-spawn timing
  };
}
```

### Pipe descriptor

```js
{
  x: Number,      // left edge of the pipe pair (px from canvas left)
  gapY: Number,   // top of the gap (px from canvas top)
  scored: Boolean // true once the bird has passed this pair
}
```

The top pipe spans `[0, gapY]` vertically; the bottom pipe spans
`[gapY + CONFIG.pipeGap, canvas.height - CONFIG.groundHeight]`.

## Module breakdown (single-file version)

```
flappy-bird.html
├── <style>        Visual layout only — no game logic
└── <script>
    ├── CONFIG     Tune-able constants (gravity, pipeGap, etc.)
    ├── State      makeState() factory
    ├── Physics    applyPhysics(), flap()
    ├── Pipes      scrollPipes(), spawnPipe()
    ├── Collision  isColliding(), rectsOverlap()
    ├── Score      updateScore()
    ├── Rendering  draw() and helpers
    ├── Input      handleInput(), event listeners
    └── Loop       update() — the main rAF callback
```

## Multi-file variant

If the user prefers a module structure (e.g. for a larger project):

```
src/
├── index.html
├── main.js        Entry — bootstrap canvas, state, event listeners
├── config.js      CONFIG object (export default)
├── state.js       makeState() (export)
├── physics.js     applyPhysics(), flap() (exports)
├── pipes.js       scrollPipes(), spawnPipe() (exports)
├── collision.js   isColliding() (export)
├── score.js       updateScore() (export)
├── render.js      draw() and sub-draws (exports)
└── loop.js        update() game loop (export)
```

Recommend the single-file approach unless the user specifically asks for a
modular structure — it has zero build-tool friction.

## Frame budget

At 60 fps each frame is ~16 ms. The entire Flappy Bird update+draw cycle
(pure JS + Canvas 2D) completes in well under 1 ms on modern hardware.
No optimisation is needed. If the user targets very old hardware or uses
sprite sheets, pre-draw static elements to an offscreen canvas.

## Reset pattern

```js
let state = makeState();

function resetState() {
  cancelAnimationFrame(state.frameId);
  state = makeState();
}
```

Always cancel the previous rAF handle before creating a new state to avoid
ghost loops running in the background.
