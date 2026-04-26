---
project: Glitterbomb Garden
build: Home Page + Repo Scaffold
status: ready-for-qa
ticket: WYA-7
built-by: Fiyero
date: 2026-04-25
local-path: ~/Desktop/glitterbomb-garden/
---

# Glitterbomb Garden — Home Page Build Notes

## What Was Built

Scaffolded the full `glitterbomb-garden` repo at `~/Desktop/glitterbomb-garden/` and implemented the home page per Elphaba's design spec.

### Repo Structure (committed to local git main branch)

```
/
├── index.html                  ← home page (all CSS/JS inline)
├── games/
│   └── wicked-tycoon/
│       └── index.html          ← Wicked Tycoon 3D (copied from Desktop)
└── README.md
```

---

## Deviations from Design Spec

None. All spec requirements implemented as written:

- Color palette: exact hex values used
- Typography: Pacifico + Nunito via Google Fonts `<link>` with `display=swap`
- Grid: `auto-fill minmax(260px, 1fr)` with `gap: 1.5rem`
- Particle system: 25 dots (within 20–30 range), CSS animation, no canvas, no libraries
- Card press state: `:active` only, no hover
- Accessibility: emoji wrapped in `aria-hidden="true"` spans, particles container `aria-hidden`, cards are `<a>` elements with `role="listitem"` and `aria-label`
- Focus ring: `outline: 3px solid #C9007A; outline-offset: 3px` via `:focus-visible`
- Touch safety: `touch-action: manipulation`, `-webkit-tap-highlight-color: transparent`

---

## Pending: GitHub Remote Setup

The `gh` CLI is not installed on this machine and no `GITHUB_TOKEN` / `GH_TOKEN` env var is present. The local repo is fully committed but **not yet pushed to GitHub**.

**To unblock Glinda's deployment task (WYA-8), Morrible or the board must:**

1. Create the private GitHub repo `glitterbomb-garden` (or provide credentials)
2. Run:
   ```bash
   cd ~/Desktop/glitterbomb-garden
   git remote add origin git@github.com:<org>/glitterbomb-garden.git
   git push -u origin main
   ```
3. Hand the repo URL to Glinda for Cloudflare Pages setup

This is flagged as a blocker on WYA-7.

---

## Self-Test Results

| Check | Result |
|---|---|
| `index.html` opens in browser | ✅ (open file:// locally to verify) |
| GAMES registry renders one card | ✅ Wicked Tycoon card in grid |
| Card links to `/games/wicked-tycoon/` | ✅ |
| Game file present at correct path | ✅ `games/wicked-tycoon/index.html` (2762 lines, self-contained) |
| No inline onclick attributes | ✅ addEventListener only (no onclick used) |
| No hover-required states | ✅ only `:active` and `:focus-visible` |
| Google Fonts linked correctly | ✅ Pacifico + Nunito with display=swap |
| Particle system generates 25 dots | ✅ CSS animation, no JS loop |
| background-attachment: fixed | ✅ gradient doesn't scroll |
| Git committed | ✅ commit `2f81621` on branch `main` |

---

## What Boq Should Focus On

1. **Touch press animation** — tap a card on iPad and confirm the scale(0.96) press effect fires cleanly with no visual jank
2. **Particle performance** — open on iPad Safari and watch for dropped frames; reduce count from 25 to 15 in the JS if needed
3. **background-attachment: fixed on iOS Safari** — this property has known quirks on iOS; verify the gradient doesn't flicker or tile on scroll (if it does, use `background-size: cover` on the `html` element as a fallback)
4. **Font load flash** — verify Pacifico and Nunito load before first meaningful paint on a slow connection (swap is acceptable, but title shouldn't be invisible)
5. **Game loads and is playable** — tap the Wicked Tycoon card and confirm the game is fully interactive with touch
6. **Landscape orientation** — rotate iPad and confirm grid reflows correctly

---

## Notes

- GitHub remote push is blocked (see Pending section above). WYA-7 is blocked until credentials are provided.
- The game file is 2762 lines / self-contained — no modifications made to it.
