---
project: Glitterbomb Garden
title: Number Munchers — 2D Grid Math Game
status: shipped
priority: medium
author: Founder (Dana) — captured by Wizard
created: 2026-04-28
shipped: 2026-04-28
commit: cbe1244
path-taken: A (direct patch by Wizard)
game-file: /Users/danahensley/Desktop/glitterbomb-garden/games/number-munchers/index.html
live-url: https://glitterbomb-garden.pages.dev/games/number-munchers/
---

# Number Munchers

Second game added to the Glitterbomb Garden private arcade. A modern reimagining of the 1986 MECC classic, built specifically as a homeschool-friendly tool: the **Muncher Rule** is modular so the game can be retargeted to any subject (vocabulary, Spanish, fractions) by swapping the rule predicate and the value generators.

---

## Why this game

Founder is homeschooling Audrey (4th grade) and Loretta (5th grade). Wicked Tycoon is the entertainment piece; Number Munchers is the **"Trojan horse" curriculum piece** — a game they'll actually want to play that doubles as drill practice.

The classic 1986 game is the proven hook. The retro Apple IIe aesthetic (deep purple bg, neon green grid, white text) is intentionally preserved.

---

## Anti-Requirements

- NOT 3D. 2D grid is faster to build, faster to load, and matches the original's nostalgia
- NOT keyboard-required. iPad is the primary device; arrow keys work as a bonus on laptops only
- NOT chrome-heavy. Single HTML file, no build step, no external libraries
- NOT generic — the rules engine, level design, and score balancing should feel curated for kids 8–11

---

## Game Design

### Grid
- **6 columns × 5 rows** = 30 cells
- Each cell holds a number (e.g. `12`) or an expression (e.g. `10+11`, `24/2`, `20-8`)
- Aspect ratio 6:5 fits an iPad in portrait or laptop landscape

### Muncher Character
- Green frog emoji 🐸 (renders cleanly on iPad Safari without an SVG asset)
- Always starts at the center cell `(2, 2)` on level start
- Center cell is auto-eaten so the player isn't punished for spawning on a wrong-rule cell

### Input — Classic Move/Munch Split (revised 2026-04-28, commit `db773b2`)

Original 1986 game: arrows move freely around the entire board, spacebar munches the current cell. Founder asked to keep that classic feel rather than collapse move+munch into a single action.

**iPad / touch:**
- **Single tap an adjacent cell** → muncher walks there, no eat
- **Double tap the muncher's own cell** → munch in place
- **Double tap an adjacent cell** → walk + munch in one motion
- 380ms double-tap detection window, tracked per-cell

**Keyboard / laptop:**
- **Arrow keys or WASD** → walk one cell, no eat
- **SPACE or ENTER** → munch the cell muncher is currently on

The status bar at the bottom of the grid teaches the rhythm contextually:
- After a single tap → "Double-tap to munch!"
- After an arrow-key move → "Press SPACE to munch this square."
- On a wrong eat → "BLECH! That was not [rule]."
- On a correct eat → "YUM! +[points]"

Internally `moveMuncherTo()` was split into a pure-movement step plus a separate `munchHere()` function. Both touch and keyboard paths share `munchHere()` so eat logic stays in one place.

#### Why this matters
Walking the whole board between munches is part of the classic game's strategy — you scout the board for valid cells before committing. The earlier merged-move-and-munch approach forced commitment on every step, which made cautious play impossible and turned the game into a coin flip on each tap.

### Lives & Score
- 3 lives at start, shown as small green muncher dots in the HUD
- Wrong munch: lose 1 life, cell shakes + flashes danger-pink
- Correct munch: `+10` plus `level × 2` bonus, cell pops green-and-fades
- Level cleared when **all valid cells** are eaten (invalid cells can be left)
- Game over at 0 lives → restart modal with final score

### Level Progression — 10 Levels
| # | Rule label | Rule predicate |
|---|------------|---------------|
| 1 | Multiples of 2 | `n % 2 === 0` |
| 2 | Multiples of 3 | `n % 3 === 0` |
| 3 | Multiples of 5 | `n % 5 === 0` |
| 4 | Prime Numbers | `isPrime(n)` (range to ~43) |
| 5 | Equals 12 | safe-eval expression equals 12 |
| 6 | Composite Numbers | `isComposite(n)` |
| 7 | Multiples of 7 | `n % 7 === 0` |
| 8 | Equals 24 | safe-eval expression equals 24 |
| 9 | Multiples of 4 | `n % 4 === 0` |
| 10 | Primes up to 50 | `isPrime(n)`, range to 50 |

Each level seeds 8–11 valid cells randomly, fills remaining 19–22 with rule-violating distractors. Generator regenerates if it accidentally produces a value matching the rule.

---

## Rules Engine

Modular predicates so future levels can be added without changing the core game loop:

```js
const MuncherRules = {
  isMultipleOf: (n, factor) => Number.isFinite(n) && n % factor === 0 && n > 0,
  isPrime:      (n) => { /* sqrt loop, evens skip, n>=2 */ },
  isComposite:  (n) => { /* opposite of prime, n>=4 */ },
  evalExpression: (expr) => {
    // SAFE: regex gate /^[\d+\-*/() ]+$/ rejects anything that isn't
    // digits + basic ops. No bare eval(). Uses Function constructor only
    // after the regex passes.
  },
  equalsTarget: (val, target) => {
    const n = (typeof val === 'string') ? evalExpression(val) : val;
    return n === target;
  },
};
```

**Security note**: founder's reference snippet used `eval()` directly. We swapped to `new Function(...)` gated by a strict regex (`/^[\d+\-*/() ]+$/`). Any cell content that contains anything besides digits, basic arithmetic operators, parens, or spaces is rejected before reaching the Function constructor. This eliminates the XSS surface even though level data is hard-coded.

---

## Visual Style — Retro Apple IIe

| Element | Color | Hex |
|---------|-------|-----|
| Page background | Deep dark purple | `#0E0420` |
| Panel/HUD background | Mid purple | `#1A0830` |
| Grid lines | Neon green | `#34c87a` |
| Cell fill | Indigo | `#2A1450` |
| Number text | White | `#FFFFFF` |
| Accent (rule label, score label) | Amber gold | `#FFE066` |
| Wrong-munch flash | Hot pink | `#FF4080` |
| Muncher | Bright green | `#34c87a` |

Animations:
- Correct munch: scale 1.15 → 1.0 + green glow → fade to empty (450ms)
- Wrong munch: 4-frame shake left/right + danger-pink background (450ms)
- Idle muncher: bob + chomp (only on intro modal)
- Game-over modal: fades in over 92% opacity overlay

---

## Future Extensions (Founder's Trojan Horse Strategy)

The rules engine + level data are decoupled. Future "skinned" Munchers variants can drop in:

- **Vocabulary Munchers**: cells hold spelling words; rule is "munch all the nouns" or "munch words with silent E"
- **Spanish Munchers**: cells hold Spanish words; rule is "munch the colors" or "munch animals"
- **Fraction Munchers**: cells hold fractions; rule is "munch all fractions equivalent to 1/2"
- **History Munchers**: cells hold dates; rule is "munch all years before 1800"

To add: extend the `LEVELS` array with a new rule + value generators. No core game changes needed.

---

## Acceptance Tests

1. ✅ Cold load on iPad Safari → start modal appears with title + START button
2. ✅ Tap START → grid populates with numbers, muncher in center, rule banner shows "MULTIPLES OF 2"
3. ✅ Tap an adjacent even number → muncher moves, score = 10, cell empties
4. ✅ Tap an adjacent odd number → muncher moves, life lost, cell shakes
5. ✅ Eat all valid cells in level 1 → automatically advances to level 2 (Multiples of 3)
6. ✅ Lose all 3 lives → game-over modal with final score + retry button
7. ✅ Beat level 10 → win modal "YOU WIN!" with stats
8. ✅ Refresh page mid-game → game restarts from level 1 (state not persisted intentionally; only high score is saved)

---

## Lineage

- Glitterbomb Garden home page registry now has 2 games: Wicked Tycoon 3D + Number Munchers
- This is the first NEW game added since launch (April 2026); validates the registry pattern works
- Future games (Spelling Garden? Spanish Sprouts? Story Builder?) follow the same shape: drop a folder under `games/<slug>/`, add one row to the GAMES registry

## Commits

- [`cbe1244`](https://github.com/dhensley92/glitterbomb-garden/commit/cbe1244) — initial Number Munchers ship (596 insertions across game + registry update)
- [`db773b2`](https://github.com/dhensley92/glitterbomb-garden/commit/db773b2) — input-model fix: separate walk from munch (classic feel)
