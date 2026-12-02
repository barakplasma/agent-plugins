# Flappy Bird Plugin

Build a complete, playable Flappy Bird clone using HTML5 Canvas and vanilla
JavaScript — no frameworks, no build tools, no dependencies.

## What this plugin does

The `flappy-bird` skill activates when you ask to build or create a Flappy
Bird game. It guides the agent through:

- **Physics** — gravity simulation and flap impulse
- **Pipes** — procedural obstacle generation and left-scroll
- **Collision** — AABB detection against pipes and the ground
- **Scoring** — increment on each cleared pipe pair
- **Game loop** — `requestAnimationFrame` with start/restart screens
- **Rendering** — Canvas 2D draw order, tilt effect, HUD

## Installation

```bash
# Install the flappy-bird plugin
/plugin install flappy-bird@agent-plugins-for-aws
```

## Usage

Just ask naturally:

> "Build a Flappy Bird game"
> "Create a Flappy Bird clone in HTML5"
> "Make a flappy bird game I can run in the browser"

The skill auto-triggers and delivers a single `flappy-bird.html` file that
opens and plays immediately in any modern browser.

## Output

A single self-contained `flappy-bird.html` file with:

- 320 × 480 canvas (mobile-friendly portrait layout)
- Click / Space / Tap input
- Procedurally generated pipe obstacles
- Score display
- Game-over and restart screens

## Extending

The skill covers common extensions in a table:

| Feature                | Approach                              |
| ---------------------- | ------------------------------------- |
| Sprite graphics        | `ctx.drawImage()` with a sprite sheet |
| Sound effects          | Web Audio API short beeps             |
| High score persistence | `localStorage`                        |
| Difficulty ramp        | Increase pipe speed every N pipes     |
| Mobile fullscreen      | `canvas.requestFullscreen()`          |
