---
name: flappy-bird
description: "Build a Flappy Bird game using HTML5 Canvas and JavaScript. Triggers
  on: build flappy bird, create flappy bird game, flappy bird clone, make a flappy
  bird, implement flappy bird. Covers physics simulation (gravity, flap impulse),
  pipe obstacle generation, collision detection, score tracking, game loop with
  requestAnimationFrame, and rendering on a 2D canvas. Use this skill whenever
  someone asks to build, create, or implement a Flappy Bird-style side-scrolling
  game."
---

# Flappy Bird

Build a complete, playable Flappy Bird clone using HTML5 Canvas and vanilla
JavaScript. This skill covers every component from the game loop to collision
detection.

## Philosophy

**Keep it simple and self-contained.** A Flappy Bird game needs no frameworks,
no build tools, and no dependencies — just a single HTML file with an inline
`<canvas>`. Deliver a working game the user can open in any browser.

## Deliverable

A single `flappy-bird.html` file (or equivalent module structure) that is
immediately playable: open in a browser, click/tap/press Space to flap, dodge
pipes, and see your score.

## Workflow

1. **Scaffold** — Set up the HTML document, canvas element, and game state
2. **Physics** — Implement gravity and flap impulse for the bird
3. **Pipes** — Generate, scroll, and recycle pipe obstacles
4. **Collision** — Detect bird–pipe and bird–ground/ceiling collisions
5. **Score** — Increment on successful pipe pass, display on canvas
6. **Game Loop** — Wire up `requestAnimationFrame`, input handling, and
   start/restart screens
7. **Polish** — Add colors, a background, and simple sound (optional)

See [architecture.md](references/architecture.md) for data-model details and
[rendering.md](references/rendering.md) for canvas drawing patterns.

## Quick Reference

### Canvas setup

```html
<canvas id="game" width="320" height="480"></canvas>
<script>
  const canvas = document.getElementById("game");
  const ctx = canvas.getContext("2d");
</script>
```

### Game state object

```js
const state = {
  bird: { x: 80, y: 240, vy: 0 },
  pipes: [],
  score: 0,
  phase: "waiting", // waiting | playing | dead
  frameId: null,
};
```

### Physics constants

```js
const GRAVITY = 0.4; // px/frame² downward acceleration
const FLAP = -8; // px/frame upward impulse on tap/click/Space
const PIPE_SPEED = 2; // px/frame leftward scroll
const PIPE_GAP = 120; // px vertical gap between top and bottom pipe
const PIPE_WIDTH = 52; // px
const BIRD_SIZE = 24; // px (square hitbox)
```

### Game loop skeleton

```js
function update() {
  if (state.phase === "playing") {
    // 1. Apply gravity to bird
    state.bird.vy += GRAVITY;
    state.bird.y += state.bird.vy;

    // 2. Scroll pipes and spawn new ones
    scrollPipes();

    // 3. Check collisions
    if (isColliding()) {
      state.phase = "dead";
      return;
    }
  }
  draw();
  state.frameId = requestAnimationFrame(update);
}
```

## Defaults

- Canvas size: **320 × 480** (portrait, mobile-friendly)
- Language: **vanilla JavaScript** (no frameworks)
- Entry point: **single HTML file** with `<style>` and `<script>` inline
- Input: **click**, **tap**, and **Space bar** all trigger a flap
- Restart: press **Space** or click after death to restart

Adjust constants in a clearly labelled `CONFIG` block so the user can tune
difficulty without hunting through the code.

## Implementation Guide

### 1. Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Flappy Bird</title>
    <style>
      body {
        margin: 0;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        background: #1a1a2e;
      }
      canvas {
        border: 2px solid #ffd700;
        display: block;
      }
    </style>
  </head>
  <body>
    <canvas id="game" width="320" height="480"></canvas>
    <script>
      /* ── CONFIG ─────────────────────────────────────── */
      const CONFIG = {
        gravity: 0.4,
        flap: -8,
        pipeSpeed: 2,
        pipeGap: 120,
        pipeWidth: 52,
        pipeInterval: 90, // frames between new pipe spawns
        birdSize: 24,
        groundHeight: 60,
      };
      /* ── BOOTSTRAP ──────────────────────────────────── */
      const canvas = document.getElementById("game");
      const ctx = canvas.getContext("2d");
      // … (see sections below)
    </script>
  </body>
</html>
```

### 2. Physics

Apply gravity every frame and add an upward impulse on input:

```js
function applyPhysics(bird) {
  bird.vy += CONFIG.gravity;
  bird.y += bird.vy;
}

function flap(bird) {
  bird.vy = CONFIG.flap;
}
```

### 3. Pipe generation and scrolling

```js
let frameCount = 0;

function scrollPipes(pipes) {
  frameCount++;

  // Spawn a new pipe pair at a random gap position
  if (frameCount % CONFIG.pipeInterval === 0) {
    const gapY =
      40 + Math.random() * (canvas.height - CONFIG.groundHeight - CONFIG.pipeGap - 80);
    pipes.push({ x: canvas.width, gapY, scored: false });
  }

  // Move existing pipes left; remove off-screen pipes
  for (let i = pipes.length - 1; i >= 0; i--) {
    pipes[i].x -= CONFIG.pipeSpeed;
    if (pipes[i].x + CONFIG.pipeWidth < 0) {
      pipes.splice(i, 1);
    }
  }
}
```

### 4. Collision detection

AABB (axis-aligned bounding box) check between bird and each pipe rect:

```js
function rectsOverlap(ax, ay, aw, ah, bx, by, bw, bh) {
  return ax < bx + bw && ax + aw > bx && ay < by + bh && ay + ah > by;
}

function isColliding(bird, pipes) {
  const bx = bird.x - CONFIG.birdSize / 2;
  const by = bird.y - CONFIG.birdSize / 2;
  const bs = CONFIG.birdSize;

  // Ground and ceiling
  if (bird.y + bs / 2 >= canvas.height - CONFIG.groundHeight) return true;
  if (bird.y - bs / 2 <= 0) return true;

  for (const pipe of pipes) {
    const topPipeH = pipe.gapY;
    const botPipeY = pipe.gapY + CONFIG.pipeGap;
    const botPipeH = canvas.height - CONFIG.groundHeight - botPipeY;

    // Top pipe
    if (rectsOverlap(bx, by, bs, bs, pipe.x, 0, CONFIG.pipeWidth, topPipeH))
      return true;
    // Bottom pipe
    if (
      rectsOverlap(bx, by, bs, bs, pipe.x, botPipeY, CONFIG.pipeWidth, botPipeH)
    )
      return true;
  }
  return false;
}
```

### 5. Scoring

Increment the score when the bird's x passes the right edge of a pipe:

```js
function updateScore(bird, pipes, scoreRef) {
  for (const pipe of pipes) {
    if (!pipe.scored && pipe.x + CONFIG.pipeWidth < bird.x) {
      pipe.scored = true;
      scoreRef.value++;
    }
  }
}
```

### 6. Rendering

See [rendering.md](references/rendering.md) for full draw functions. Minimal
example:

```js
function draw(bird, pipes, score, phase) {
  // Sky
  ctx.fillStyle = "#70c5ce";
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // Pipes
  ctx.fillStyle = "#73bf2e";
  for (const pipe of pipes) {
    ctx.fillRect(pipe.x, 0, CONFIG.pipeWidth, pipe.gapY);
    ctx.fillRect(
      pipe.x,
      pipe.gapY + CONFIG.pipeGap,
      CONFIG.pipeWidth,
      canvas.height,
    );
  }

  // Bird
  ctx.fillStyle = "#ffd700";
  ctx.fillRect(
    bird.x - CONFIG.birdSize / 2,
    bird.y - CONFIG.birdSize / 2,
    CONFIG.birdSize,
    CONFIG.birdSize,
  );

  // Score
  ctx.fillStyle = "#fff";
  ctx.font = "bold 24px sans-serif";
  ctx.textAlign = "center";
  ctx.fillText(score, canvas.width / 2, 40);

  if (phase === "waiting") {
    ctx.fillText("Click / Space to start", canvas.width / 2, canvas.height / 2);
  }
  if (phase === "dead") {
    ctx.fillText("Game Over — Score: " + score, canvas.width / 2, canvas.height / 2 - 20);
    ctx.fillText("Click / Space to restart", canvas.width / 2, canvas.height / 2 + 20);
  }
}
```

### 7. Input and game loop wiring

```js
function handleInput() {
  if (state.phase === "waiting") {
    state.phase = "playing";
  } else if (state.phase === "playing") {
    flap(state.bird);
  } else if (state.phase === "dead") {
    resetState();
    state.phase = "playing";
  }
}

document.addEventListener("keydown", (e) => {
  if (e.code === "Space") {
    e.preventDefault();
    handleInput();
  }
});
canvas.addEventListener("click", handleInput);
canvas.addEventListener("touchstart", (e) => {
  e.preventDefault();
  handleInput();
});

requestAnimationFrame(update);
```

## Security and Quality Notes

- No user input is ever inserted into the DOM as HTML — no XSS surface.
- All game state is in a plain JS object — easy to inspect and reset.
- Use `cancelAnimationFrame(state.frameId)` before restarting to prevent
  duplicate loops.

## Extending the Game

| Feature           | Approach                                          |
| ----------------- | ------------------------------------------------- |
| Sprite graphics   | Replace `fillRect` with `ctx.drawImage()`         |
| Sound effects     | Web Audio API — short `AudioContext` beep on flap |
| High score        | `localStorage.setItem('highScore', score)`        |
| Difficulty ramp   | Increase `CONFIG.pipeSpeed` every N pipes         |
| Animated bird     | Cycle through sprite frames in the draw function  |
| Mobile fullscreen | `canvas.requestFullscreen()` on first touch       |
