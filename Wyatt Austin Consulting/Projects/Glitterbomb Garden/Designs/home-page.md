---
project: Glitterbomb Garden
doc-type: design
component: Home Page
status: ready-for-build
author: Elphaba
created: 2026-04-25
handoff: Fiyero
---

# Glitterbomb Garden — Home Page Design Doc

---

## VIBE

You open the site and something sparkles. Not in a cheap-glitter-on-construction-paper way — in a you-just-stepped-into-an-enchanted-clearing way. The background breathes softly with muted fairy-garden greens and dusk-pink sky tones, and tiny points of light drift upward like fireflies that can't decide if they're stars. The header reads **Glitterbomb Garden** in a font that feels like it was hand-lettered by a fairy who also studied design. Everything is warm, rounded, and impossibly cute — the kind of site that makes a 9-year-old gasp and immediately show her sister. Nothing is harsh, nothing is loud, nothing is boxy. This is a garden, not an app store.

---

## Core User Experience

Audrey and Loretta open their iPads, the site loads fast, and a soft garden scene greets them. They see a grid of chunky, sparkly game cards — each one its own little world. They tap a card with their finger; it gives a satisfying springy press animation, and they're taken to the game. That's it. No confusion, no menus to navigate, no decisions to make other than "which game do I want to play?" When a new game gets added, a new card appears in the grid, and the site stays just as simple. The home page is a launpad, not a dashboard — joy first, friction never.

---

## Anti-Requirements

The home page must NOT be:

- **Dark mode by default.** This is a fairy garden. It is pink and bright and alive.
- **A generic game portal.** No leaderboards, ratings, "recently played," or any dashboard cruft.
- **Heavy.** No video backgrounds, no autoplay audio, no libraries over 50KB total (glitter effect included).
- **Hover-dependent.** Primary target device has no cursor. No state changes that require hover.
- **Text-heavy.** Card titles and one short tagline max. No descriptions, FAQs, or instructions on the home page.
- **Adult-looking.** No sans-serif utility typography, no card borders in grayscale, no Material Design or Bootstrap defaults.
- **Broken on Safari/WebKit.** Every CSS property used must be verified Safari-safe. No cutting-edge CSS that needs a Blink flag.

---

## Color Palette

| Role | Name | Hex |
|---|---|---|
| Page background (top) | Dusk Rose | `#FFDDF0` |
| Page background (bottom) | Garden Sage | `#D4EDDA` |
| Background gradient direction | top → bottom | — |
| Card background | Petal White | `#FFF5FA` |
| Card border | Blush Gold | `#F5C6E0` |
| Card border shimmer accent | Fairy Gold | `#FFD700` |
| Primary text | Plum Ink | `#5E2750` |
| Secondary text / tagline | Dusty Mauve | `#9B5E80` |
| Header title text | Fairy Gold | `#FFD700` with `#C9007A` text-shadow (2px offset, no blur) |
| Particle / glitter dots | Cycling: `#FFD700`, `#FF9ED2`, `#C8F7DC`, `#FFFFFF` | — |
| Card active/press state | Deeper Petal | `#F7C5E3` | 

All colors are web-safe and pass WCAG AA contrast for Plum Ink text on Petal White backgrounds.

---

## Typography

**Header font:** *Pacifico* (Google Fonts, single weight 400). Used exclusively for the site title "Glitterbomb Garden". Load via `<link>` in `<head>`, `display=swap`.

**Card title font:** *Nunito* (Google Fonts, weights 700 and 800). Rounded, friendly, highly legible. Used for game card titles.

**Tagline / body font:** *Nunito* weight 400. Used for card taglines and any UI micro-copy.

No other fonts. No system fonts in visible UI (only fallbacks in the CSS stack for loading flash prevention).

### Type Scale

| Element | Font | Weight | Size (mobile/iPad) | Size (laptop) |
|---|---|---|---|---|
| Site title | Pacifico | 400 | 2.4rem | 3.2rem |
| Card title | Nunito | 800 | 1.2rem | 1.3rem |
| Card tagline | Nunito | 400 | 0.9rem | 0.95rem |
| "Pick a game!" subheadline | Nunito | 700 | 1.1rem | 1.2rem |

---

## Layout

### Page Structure (top to bottom)

```
┌─────────────────────────────────────────────────────┐
│                    HEADER                           │
│          🌸 Glitterbomb Garden 🌸                   │
│         "Pick a game, little fairy!"                │
├─────────────────────────────────────────────────────┤
│                                                     │
│              GAME CARD GRID                         │
│         [ Card ] [ Card ] [ Card ]                  │
│         [ Card ] [ Card ] ...                       │
│                                                     │
├─────────────────────────────────────────────────────┤
│                    FOOTER                           │
│          Made with 💖 for Audrey & Loretta          │
└─────────────────────────────────────────────────────┘
```

### Background
- Full-viewport CSS gradient: `linear-gradient(180deg, #FFDDF0 0%, #D4EDDA 100%)`
- Applied to `body` or a full-viewport wrapper `div`
- Gradient does NOT scroll — it is `background-attachment: fixed`

### Header
- Centered, `padding: 2.5rem 1rem 1.5rem`
- Site title: Pacifico, Fairy Gold with Plum shadow
- Two decorative flower emoji flank the title: `🌸 Glitterbomb Garden 🌸`
- Subheadline below title: `"Pick a game, little fairy!"` in Nunito 700, Dusty Mauve
- No navigation bar. No hamburger menu. No user account UI (auth is handled by Cloudflare Access before the page loads).

### Game Card Grid
- CSS Grid container: `display: grid`
- Column definition: `grid-template-columns: repeat(auto-fill, minmax(260px, 1fr))`
- Gap: `gap: 1.5rem`
- Padding: `padding: 1.5rem 1.5rem 3rem`
- Max-width: `max-width: 1100px; margin: 0 auto`
- Cards are rendered by iterating a `GAMES` registry array (see Card Spec below)

### Footer
- `padding: 1rem`
- Text: `Made with 💖 for Audrey & Loretta`
- Font: Nunito 400, Dusty Mauve, centered
- No links in footer

---

## Game Card Component Spec

Each entry in `GAMES` renders one card. The registry is a simple JS array at the top of the page script:

```js
const GAMES = [
  {
    slug: "wicked-tycoon",
    title: "Wicked Tycoon 3D",
    tagline: "Build your empire, defy gravity.",
    emoji: "🧙‍♀️",
    accentColor: "#7B2FBE"   // optional per-card accent; falls back to Blush Gold if omitted
  },
  // future games added here
];
```

### Card Anatomy

```
┌──────────────────────────────────┐
│                                  │
│         [ EMOJI ]  (large)       │  ← emoji display area, centered
│                                  │
│         Card Title               │  ← Nunito 800, Plum Ink
│         Short tagline here       │  ← Nunito 400, Dusty Mauve
│                                  │
└──────────────────────────────────┘
```

### Card CSS Spec

```
background: #FFF5FA
border: 2px solid #F5C6E0
border-radius: 20px
padding: 2rem 1.5rem
text-align: center
cursor: pointer
box-shadow: 0 4px 16px rgba(200, 100, 160, 0.15)
transition: transform 120ms ease, box-shadow 120ms ease
```

- **Emoji display:** `font-size: 3.5rem; display: block; margin-bottom: 0.75rem`
- **Card title:** `font-size: 1.2rem; font-weight: 800; color: #5E2750; margin-bottom: 0.25rem`
- **Tagline:** `font-size: 0.9rem; font-weight: 400; color: #9B5E80`
- The entire card is a link (`<a href="/games/{slug}/">`) wrapping all interior content
- `text-decoration: none` on the anchor
- If `accentColor` is set, apply it as a 2px top border accent: `border-top: 4px solid {accentColor}`

### Card Press State (Touch / Active)

No hover states. Active/press state only:

```css
.game-card:active {
  transform: scale(0.96);
  box-shadow: 0 2px 8px rgba(200, 100, 160, 0.2);
  background: #F7C5E3;
}
```

This gives a satisfying "push" on tap with no hover dependency.

---

## Glitter / Particle Animation

A lightweight CSS + vanilla JS particle system. No canvas required. No external libraries.

### Behavior
- 20–30 small dots float upward from random horizontal positions
- Each dot: 4–8px diameter, circular (`border-radius: 50%`)
- Colors cycle through: `#FFD700`, `#FF9ED2`, `#C8F7DC`, `#FFFFFF`
- Opacity: start at 0, peak at 0.8, fade back to 0 as they reach top
- Duration: 4–8 seconds per particle (randomized per particle)
- Position: fixed, `z-index: 0`, behind all content (`z-index: 1` on header and grid)
- Pointer events: `none` — particles never intercept taps

### Implementation Approach

Fiyero should generate particles as `<div>` elements injected into a `#particles` fixed overlay `div`. Each particle:

```
position: fixed
bottom: 0
left: {random 0–100}%
width/height: {random 4–8}px
border-radius: 50%
background: {pick from palette}
animation: float-up {random 4–8}s linear infinite
animation-delay: {random 0–6}s
pointer-events: none
opacity: 0
```

`@keyframes float-up`: `from { transform: translateY(0); opacity: 0; } 30% { opacity: 0.8; } to { transform: translateY(-100vh); opacity: 0; }`

Particles are generated once on `DOMContentLoaded`. No ongoing JS loop needed — CSS handles the animation.

**Performance note:** Use `will-change: transform` on particle elements. Test on iPad (A-series chip) — if frame rate drops, reduce particle count to 15.

---

## Responsive Behavior

Primary target is iPad (Safari, ~820px–1024px viewport width). Secondary is laptop.

| Viewport | Columns | Card min-width | Header title size |
|---|---|---|---|
| < 480px (phone, edge case) | 1 | full width | 1.8rem |
| 480px–767px | 2 | 200px | 2.0rem |
| 768px–1023px (iPad portrait) | 2–3 (auto-fill 260px) | 260px | 2.4rem |
| 1024px+ (iPad landscape / laptop) | 3–4 (auto-fill 260px) | 260px | 3.2rem |

`auto-fill` with `minmax(260px, 1fr)` handles the column math automatically — Fiyero does not need breakpoint-specific grid overrides for the card grid. Only the header type size needs explicit breakpoints (one `@media (min-width: 1024px)` is sufficient).

---

## Interaction — Device by Device

### iPad (Primary)

- All interactions are tap-only
- No hover states anywhere
- Card `:active` press state provides all interaction feedback
- Scroll: natural iOS scroll, no custom scroll hijacking
- Tap target minimum: 48×48px (cards will be much larger — no issue)
- Particle animation: should be gentle enough not to drain battery; tested at ≤30 particles
- Font rendering: Google Fonts load via `<link>` with `display=swap`; Pacifico loads quickly — no flash concerns

### Laptop / Desktop (Secondary)

- Same layout, no hover states added
- Cursor changes to `pointer` on cards (standard UX, no custom cursor)
- Tab navigation works: cards are `<a>` elements, focus ring should use `outline: 3px solid #C9007A; outline-offset: 3px`
- Particles remain active (desktop GPU handles it trivially)

---

## Accessibility Notes

- Color contrast: Plum Ink (`#5E2750`) on Petal White (`#FFF5FA`) — passes WCAG AA (ratio ~7.5:1)
- All cards are `<a>` elements — keyboard navigable by default
- Emoji in site title should be wrapped: `<span aria-hidden="true">🌸</span>` so screen readers don't read "rosette"
- Card emoji: `<span aria-hidden="true">{emoji}</span>` — card title provides the accessible label
- Particles: `aria-hidden="true"` on the `#particles` container

---

## File Structure (for Fiyero)

The home page lives at the repo root as `index.html`. All dependencies are either Google Fonts (linked) or inline CSS/JS within `index.html`. No build step required for the home page.

```
/
├── index.html          ← home page (single file, all CSS+JS inline or in <style>/<script>)
├── games/
│   └── wicked-tycoon/
│       └── index.html  ← game (self-contained, not touched by this doc)
```

The `GAMES` registry lives in a `<script>` block at the bottom of `index.html`. Adding a new game = adding one object to that array.

---

## What This Doc Does NOT Cover

- Auth / Cloudflare Access setup (infrastructure concern, not home page design)
- Individual game pages (each game is self-contained with its own theme)
- Any admin or game management UI (not in scope)
- Error states / 404 (separate design if needed)
