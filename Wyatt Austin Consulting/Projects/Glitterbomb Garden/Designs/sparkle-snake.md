---
project: Glitterbomb Garden
title: Sparkle Snake — Nokia-style Snake Game
status: shipped
priority: medium
author: Founder (Dana)
created: 2026-04-28
shipped: 2026-04-28
commit: e353044
game-file: /Users/danahensley/Desktop/glitterbomb-garden/games/snake/index.html
live-url: https://glitterbomb-garden.pages.dev/games/snake/
---

# Sparkle Snake

Third game added to the Glitterbomb Garden private arcade. A Nokia-style snake game skinned in the Glinda / fantasy palette. Food is a pulsing gold crown gem. The snake is a shimmering pink ribbon. Eating a crown triggers a sparkle burst particle animation.

---

## Why this game

Sparkle Snake fills the "quick-burst, muscle-memory" slot in the arcade. Wicked Tycoon is long-form idle; Number Munchers is structured drill. Snake is pick-up-and-play in under 5 seconds — great for a short break between lessons or between Tycoon sessions. The Nokia DNA means the girls may already know the concept; the Glinda skin makes it feel native to the garden.

---

## Anti-Requirements

- NOT the Nokia green-on-black aesthetic — this is a fantasy arcade. The palette must match the garden.
- NOT an `alert()` for game over — that blocks the thread and looks terrible on iPad. Modal overlays only.
- NOT `setInterval` for the game loop — use `requestAnimationFrame` + manual tick throttle for smooth 60fps rendering.
- NOT an emoji food item — emoji render inconsistently across devices. The crown is drawn as a canvas path.

---

## Game Design

### Board
- **20×20 tile grid** drawn on a 400×400 `<canvas>` element
- CSS scales the canvas to the container width — logical resolution never changes
- Faint pink grid lines at `rgba(255, 175, 220, 0.05)` — visible but not distracting

### Snake
- Starts as a 3-segment worm at center tile `(10, 10)`
- **Head:** hot pink (`#FF4FB1`) rounded rect with glow shadow. Eyes rendered as 2×2 white pixel pairs, offset in the direction of travel so they always face forward.
- **Body:** alternating `#FF4FB1` / `#FFB8DC` rounded rects for a ribbon effect. Every 3rd segment gets a small white sparkle dot center.
- Grows by 1 segment on each crown eaten (tail is not removed that tick)

### Food — Crown Gem
- Gold diamond shape drawn with a 6-point canvas path (not an emoji)
- Tiny white gem dot at the tip
- Shadow blur pulses via `Math.sin(performance.now() / 240)` — alive, not static

### Speed Escalation
- Starts at **160ms per tick**
- Every **5 crowns** eaten (every 50 pts), tick drops by 20ms
- Floors at **70ms** — playably fast but not impossible for kids

### Scoring
- `+10` per crown
- High score persisted to `localStorage` key `glitterbomb_snake_v1`
- Status line gives contextual feedback: "+10 crown! Keep going!" or "✨ SPEED UP! ✨"

### Lives
- None — classic Snake has one life. Game Over returns you to the modal.

---

## Controls

### Keyboard / Laptop
| Input | Action |
|-------|--------|
| Arrow keys | Turn snake |
| WASD | Turn snake (alternate) |
| Space / P | Pause / Resume |

### iPad / Touch
- **Swipe** on the canvas — 24px minimum drag threshold to prevent accidental turns from taps
- **On-screen D-pad** — 3×3 button grid below canvas (▲ ◀ ▼ ▶) for when swipe is awkward in portrait mode

### 180° Turn Prevention
If the snake has more than 1 segment, reversing direction is rejected. Prevents instant self-bite on reflex.

---

## Collision Detection

| Type | Method |
|------|--------|
| Wall | Head `x` or `y` outside `[0, 19]` |
| Self | Head position compared against every body segment (full scan, not i≥4) |

---

## Architecture

```
index.html (~510 lines, single file, zero dependencies)
├── <style>          CSS custom properties + layout (HUD, canvas frame, D-pad, modals)
├── #hud             Score / Best / Pause button
├── #canvas-wrap     Canvas container (sparkle burst divs appended here)
│   └── <canvas>     400×400 logical, CSS-scaled
├── #dpad            3×3 directional button grid
├── #status          Single-line contextual hint text
├── .modal-overlay   Start screen + Game Over screen (innerHTML swapped on game over)
└── <script>         IIFE — all game logic
```

### Game Loop

```js
function loop(now) {
  if (!paused && (now - lastTick) >= tickMs) {
    step();       // move snake, check collisions, eat food
    lastTick = now;
  }
  draw();         // renders every frame at 60fps regardless of tick
  raf = requestAnimationFrame(loop);
}
```

Rendering is decoupled from game logic. Snake moves at `tickMs` intervals; canvas redraws every frame. This keeps animations (crown pulse, sparkle divs) smooth even when tick speed is slow.

### Sparkle Burst

On crown eat, 8 DOM `<div>` elements spawn at the canvas pixel coordinate of the eaten crown. Each gets `--dx` / `--dy` CSS custom properties set to random radial directions and animates outward via `@keyframes sparkleAway`. They self-remove after 820ms via `setTimeout`.

```js
for (let i = 0; i < 8; i++) {
  const angle = (i / 8) * Math.PI * 2;
  dot.style.setProperty('--dx', Math.cos(angle) * 32 + 'px');
  dot.style.setProperty('--dy', Math.sin(angle) * 32 + 'px');
  $wrap.appendChild(dot);
  setTimeout(() => dot.remove(), 820);
}
```

### Food Placement

Loop random positions until a tile not occupied by any snake segment is found. Sufficient for a 20×20 grid.

---

## Visual Style — Glinda Palette

| Token | Hex | Use |
|-------|-----|-----|
| `--bg` | `#1B0830` | HUD background, modal background |
| `--bg-deep` | `#0E0420` | Page radial gradient |
| `--snake-1` | `#FF4FB1` | Snake head, odd body segments, borders |
| `--snake-2` | `#FFB8DC` | Even body segments |
| `--snake-head` | `#FFE066` | (alias for accent gold) |
| `--food` | `#FFD700` | Crown gem fill |
| `--food-glow` | `#FFE680` | Crown shadow / sparkle dots |
| `--accent` | `#FFE066` | Score labels, D-pad text, modal headers |
| `--danger` | `#FF4080` | Game Over modal state |

---

## Future Extensions

**Sound effects (no assets needed):**
```js
const ac = new AudioContext();
const osc = ac.createOscillator();
osc.frequency.value = 880;
osc.connect(ac.destination);
osc.start(); osc.stop(ac.currentTime + 0.08);
```

**Link score to tycoon wallet:** At the `score += 10` line, write to a shared `localStorage` key. Tycoon reads it on next load and credits the balance.

**Bonus crown:** Spawn a larger crown (worth 50 pts) every 10 regular crowns. Branch inside `step()` after the food-match check.

**Wrap-around walls:** Change collision check from "out of bounds → game over" to modulo wrap. Makes the game easier for younger players.

---

## Acceptance Tests

1. ✅ Cold load on iPad Safari → start modal with crown emoji, title, instructions, START button
2. ✅ Tap START → modal dismisses, snake sits still at center, status prompts to swipe or press arrow
3. ✅ Swipe right on canvas → snake begins moving right
4. ✅ Swipe in opposite current direction → turn ignored, snake continues forward
5. ✅ Snake head reaches crown → score +10, sparkle burst fires, new crown appears
6. ✅ Score reaches 50 → status line shows "✨ SPEED UP! ✨"
7. ✅ Snake hits wall → Game Over modal with final score, Best score, PLAY AGAIN button
8. ✅ Snake bites own body → Game Over same as wall
9. ✅ PAUSE button → snake freezes, button reads RESUME, Space key also toggles
10. ✅ High score persists across page refresh via localStorage
11. ✅ D-pad buttons change direction same as swipe/keyboard
12. ✅ "← back to garden" link in both modals returns to home page

---

## Lineage

- Third game shipped to Glitterbomb Garden (April 2026)
- Validates that the arcade pattern (drop a folder, register in `GAMES` array) scales to a third game without friction
- Snake sits next to Wicked Tycoon (long-form idle) and Number Munchers (structured drill) — fills the "quick burst" slot

## Commits

- [`e353044`](https://github.com/dhensley92/glitterbomb-garden/commit/e353044) — feat: add Sparkle Snake — Glinda-themed snake game (3rd arcade game)
