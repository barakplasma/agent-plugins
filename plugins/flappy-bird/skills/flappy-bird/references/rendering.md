# Flappy Bird Rendering

All drawing happens on a single `CanvasRenderingContext2D`. Call the full
`draw()` function at the end of every `update()` tick — there is no partial
redraw optimisation needed for a game this small.

## Draw order (back to front)

1. Sky background
2. Pipes
3. Ground
4. Bird
5. HUD (score)
6. Overlay text (waiting / game-over screens)

## Full draw function

```js
function draw(state) {
  const { bird, pipes, score, phase } = state;
  const W = canvas.width;
  const H = canvas.height;
  const G = CONFIG.groundHeight;

  // 1. Sky
  ctx.fillStyle = "#70c5ce";
  ctx.fillRect(0, 0, W, H);

  // 2. Pipes
  ctx.fillStyle = "#73bf2e";
  for (const pipe of pipes) {
    // Top pipe
    ctx.fillRect(pipe.x, 0, CONFIG.pipeWidth, pipe.gapY);
    // Pipe cap (top)
    ctx.fillRect(pipe.x - 3, pipe.gapY - 20, CONFIG.pipeWidth + 6, 20);

    // Bottom pipe
    const botY = pipe.gapY + CONFIG.pipeGap;
    ctx.fillRect(pipe.x, botY, CONFIG.pipeWidth, H - G - botY);
    // Pipe cap (bottom)
    ctx.fillRect(pipe.x - 3, botY, CONFIG.pipeWidth + 6, 20);
  }

  // 3. Ground
  ctx.fillStyle = "#ded895";
  ctx.fillRect(0, H - G, W, G);
  ctx.fillStyle = "#bfb25e";
  ctx.fillRect(0, H - G, W, 4);

  // 4. Bird (rounded rectangle)
  const bx = bird.x - CONFIG.birdSize / 2;
  const by = bird.y - CONFIG.birdSize / 2;
  const bs = CONFIG.birdSize;
  const tilt = Math.min(Math.max(bird.vy * 3, -30), 70); // degrees

  ctx.save();
  ctx.translate(bird.x, bird.y);
  ctx.rotate((tilt * Math.PI) / 180);
  ctx.fillStyle = "#ffd700";
  ctx.beginPath();
  ctx.roundRect(-bs / 2, -bs / 2, bs, bs, 6);
  ctx.fill();
  // Eye
  ctx.fillStyle = "#fff";
  ctx.beginPath();
  ctx.arc(bs / 4, -bs / 4, 4, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = "#333";
  ctx.beginPath();
  ctx.arc(bs / 4 + 1, -bs / 4, 2, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // 5. Score
  ctx.fillStyle = "#fff";
  ctx.strokeStyle = "#333";
  ctx.lineWidth = 3;
  ctx.font = "bold 28px sans-serif";
  ctx.textAlign = "center";
  ctx.strokeText(String(score), W / 2, 48);
  ctx.fillText(String(score), W / 2, 48);

  // 6. Overlay
  if (phase === "waiting") {
    drawOverlay("Flappy Bird", "Click / Space / Tap to start");
  } else if (phase === "dead") {
    drawOverlay("Game Over", `Score: ${score} — Click / Space to retry`);
  }
}

function drawOverlay(title, subtitle) {
  const W = canvas.width;
  const H = canvas.height;
  ctx.fillStyle = "rgba(0,0,0,0.45)";
  ctx.fillRect(0, 0, W, H);

  ctx.fillStyle = "#ffd700";
  ctx.font = "bold 32px sans-serif";
  ctx.textAlign = "center";
  ctx.fillText(title, W / 2, H / 2 - 20);

  ctx.fillStyle = "#fff";
  ctx.font = "16px sans-serif";
  ctx.fillText(subtitle, W / 2, H / 2 + 16);
}
```

## Tilt effect

Rotate the bird sprite based on vertical velocity — tilt nose up on flap,
nose down in free fall. The clamp keeps the rotation from looking absurd:

```js
const tilt = Math.min(Math.max(bird.vy * 3, -30), 70); // degrees
```

## `ctx.roundRect` compatibility

`roundRect` is available in all modern browsers (Chrome 99+, Firefox 112+,
Safari 15.4+). For older targets, replace with a manual arc path:

```js
function roundRect(ctx, x, y, w, h, r) {
  ctx.beginPath();
  ctx.moveTo(x + r, y);
  ctx.lineTo(x + w - r, y);
  ctx.quadraticCurveTo(x + w, y, x + w, y + r);
  ctx.lineTo(x + w, y + h - r);
  ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
  ctx.lineTo(x + r, y + h);
  ctx.quadraticCurveTo(x, y + h, x, y + h - r);
  ctx.lineTo(x, y + r);
  ctx.quadraticCurveTo(x, y, x + r, y);
  ctx.closePath();
}
```

## Sprite-sheet upgrade

Replace the rectangle bird with a sprite image:

```js
const birdImg = new Image();
birdImg.src = "bird.png"; // 3-frame sprite strip (wings up / mid / down)

function drawBird(bird, frameCount) {
  const frame = Math.floor(frameCount / 5) % 3; // cycle every 5 game frames
  ctx.save();
  ctx.translate(bird.x, bird.y);
  ctx.rotate((tilt * Math.PI) / 180);
  ctx.drawImage(
    birdImg,
    frame * 34, 0, 34, 24, // source: frame strip
    -17, -12, 34, 24,       // dest: centred on bird origin
  );
  ctx.restore();
}
```
