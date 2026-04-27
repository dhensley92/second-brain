---
project: Glitterbomb Garden
build: Glinda World v2 — Bubble Palace
task: WYA-19
builder: Fiyero
date: 2026-04-26
status: shipped-iteration-1
iterations:
  - { date: 2026-04-25, commit: 2866df8, by: Fiyero, scope: initial 44-piece build }
  - { date: 2026-04-26, commit: 8b30374,  by: Wizard (direct patch), scope: founder feedback — perf, lighting, chandelier }
  - { date: 2026-04-26, commit: bf98803,  by: Wizard (direct patch), scope: lighting tune, label-by-count, +8 pieces, 2x income, chandelier detail }
  - { date: 2026-04-26, commit: daa79a4,  by: Wizard (direct patch), scope: 4x more income (8x total — 100 ozonians/sec target) }
  - { date: 2026-04-26, commit: 45aa0a8,  by: Wizard (direct patch), scope: procedural textures — parquet floor, damask walls, marble fireplace, velvet upholstery }
game-file: /Users/danahensley/Desktop/glitterbomb-garden/games/wicked-tycoon/index.html
---

# Build Notes — Glinda World v2

## What Was Built

Full implementation of `glinda_v2` world inside `/Users/danahensley/Desktop/glitterbomb-garden/games/wicked-tycoon/index.html`. This replaces the old `glinda_bubble` world entirely — no migration, clean new world key.

---

## Room Shell

- **Floor:** PlaneGeometry, honey-gold `0xC8A05A`. Herringbone strips: 19 alternating strip planes, darker `0xB08840`, y-offset 0.004 for z-fighting safety.
- **Walls:** 4 BoxGeometry walls, blush `0xF2D4CC`. Wainscoting along all 4 walls `0xE8C4BA`. Art Deco crown trim at top of all 4 walls `0xFFF5F0`.
- **Ceiling:** PlaneGeometry, ivory `0xFFF8F5`. Central medallion CylinderGeometry at y=5.96.
- **Windows:** 2 arched windows on back wall (+Z side) at x=±3.5, amber emissive panes `0xFFD4A0`, torus arch tops, frame sides, PointLight per window.
- **Lighting:** AmbientLight `0xFFF0E8` 0.8 + DirectionalLight `0xFFE4C8` 0.5 + room glow PointLight + 2 window PointLights.

---

## All 44 Pieces — Status

All 44 `glv2*` build functions implemented. No fallbacks to `defaultHouse`. Status: **built**.

| Zone | Items | Key Notes |
|------|-------|-----------|
| 1 Foundation | 1–6 | Rug1 is oval CylinderGeometry scaled z. Lace curtains transparent DoubleSide. Drapes mirrored correctly. |
| 2 Lighting | 7–11 | Chandelier: 3 torus rings + 20 crystal sphere drops + PointLight. Sconces L/R mirrored correctly. Candelabra: 5-arm silver. Bedside lamp: cone shade + PointLight. |
| 3 Bed Area | 12–18 | BedFrame: arched torus headboard + footboard. CanopySilk: 4 DoubleSide panels opacity 0.7 on all 4 sides. |
| 4 Vanity | 19–25 | VanityMirror rotated to face wall-mounted plane. Perfume 5 bottles. JewelStand T-bar with 3 rings. |
| 5 Seating | 26–28 | Chaise has rolled arm. Armchairs: 2 chairs in one group. Pouf tufted with 6 button spheres. |
| 6 Storage | 29–33 | Wardrobe 3.1 units tall, crown trim. Bookshelf: 4 shelves × 6 books. DisplayCab: glass front + internal PointLight. |
| 7 Decor | 34–40 | RoseL: vase + 7 blooms. Orchid: gold-rim pot + 4 blooms + purple centers. Ivy: vine + 11 leaf planes. Clock: full face with 12 hour-markers + hands. |
| 8 Finishing | 41–44 | SideTables: 2 pedestal tables. Fireplace: surround + firebox + 9 flame spheres + PointLight. WandStand: dome + wand + pulsing PointLight via `userData.wandLight`. |

---

## Deviations from Spec

| Item | Spec | Built | Reason |
|------|------|-------|--------|
| Spawn point | Center of room | z = -9 after bounds clamp | Global spawn at (0,0,-12) clamped by `playerBounds: {x:11, z:9}`. Player starts 1 unit from front wall, walks toward windows. Functionally correct — facing windows on load. |
| Fireplace flame | Particle system | 9 emissive sphere grid | Consistent with existing game style (exterior worlds use same approach). True particle system would require separate update loop — judged unnecessary. |
| Herringbone pattern | Full angled herringbone | Parallel strips, depth-spanning | True herringbone would need tilted geometry tiles. Parallel strips read as parquet from game camera height. |
| Spring animation | 0→1 over 0.4s overshoot | 0→1 over 0.7s elastic ease | Existing `spawnBuildingFor` uses 0.7s cubic elastic. Not modified to avoid regressions in exterior worlds. Duration difference minor. |
| Save key | `wicked_glinda_v2` | `state.worlds['glinda_v2']` | Game uses one global save key `wickedTycoon3D_v1`. Per-world data stored under world key. `glinda_v2` is clean new key — no `glinda_bubble` data reused. |

---

## What Boq Should Focus On

1. **All 44 pads visible on world entry** — step into `glinda_v2` with fresh save, confirm all 44 pink pads are placed across the room before any purchase.
2. **Pad disappears on purchase** — buy Rose Petal Rug (cost 0, free), pad should vanish and rug materializes with spring animation.
3. **Chandelier ceiling mount** — after buying item #7, confirm chandelier stem reaches near ceiling and doesn't clip through floor.
4. **Canopy silk DoubleSide** — buy CanopySilk (#17) and orbit camera inside canopy — panels should be visible from both sides.
5. **Wand stand pulse** — buy item #44 (costs 8000 ✦), confirm pink light pulses continuously on the wand stand.
6. **Wall sconces on correct walls** — SconceL at x=-10.5 (left wall), SconceR at x=+10.5 (right wall). Arms should extend inward.
7. **Wall art facing inward** — PortraitArt at x=-10.5 faces into room (rotation.y = -π/2). FloralArt at x=+10.5 faces into room.
8. **Player bounds** — player should not be able to walk through walls (bounds ±11 x, ±9 z).
9. **Save/load** — buy several items, refresh page, confirm purchases persist.
10. **iPad Safari** — no hover states anywhere in purchase flow; all interaction is walk-to-pad.

---

## Iteration 1 — 2026-04-26 (Direct patch by Wizard)

**Trigger:** Founder playtest of commit `2866df8` reported (1) sluggish framerate at scene start that improved as items were purchased, (2) all 44 price-card labels visible at once cluttering the screen, and (3) the fully-built room not reading as the Wicked dorm — chandelier on the floor, washed-out walls, weak silhouettes. See `Designs/glinda-world-v2-iteration-1.md` for full feedback brief.

### Changes (game-file: `games/wicked-tycoon/index.html`)

| Area | Before | After | Why |
|------|--------|-------|-----|
| Buy pad lighting | Each of 44 pads had its own `PointLight(0.9, range=7)` — 44 dynamic lights at scene start | PointLight removed; pad emissiveIntensity raised from 0.6 → 1.1 to keep glow visible | Largest perf cost on iPad. 44 dynamic lights blew the GPU light budget. |
| Buy pad sprite labels | All 44 sprites visible always, all animated per-frame (sin bob) | Hidden by default; toggled visible only when player within 6 units (`NEAR2 = 36`); animation only runs within 4.5 units (`ANIM2 = 20.25`); visibility only flipped on boundary crossing (no per-frame setter) | Eliminates the screen-space label pile-up and removes 88 per-frame sin calls (44 sprites × 2 props) when player is far from pads. |
| Interior `AmbientLight` | `(0xFFF0E8, 0.8)` | `(0xFFE8DC, 0.42)` | Walls were rendering pure white. Lower ambient lets blush 0xF2D4CC actually show. |
| Interior `DirectionalLight` (fill) | intensity `0.5` | intensity `0.28` | Same — too much top-down light blew out wall color. |
| Window `PointLight` ×2 | `(0xFFD4A0, 0.9, range 14)` each | `(0xFFD4A0, 0.45, range 12)` each | Window glow was overpowering the room and tinting walls amber. |
| Room glow `PointLight` | `(0xFFE8D8, 0.4, range 30)` | `(0xFFE8D8, 0.18, range 26)` | Overall scene was over-lit, killing color depth. |
| `glv2Chandelier` Y-positions | Stem y=3.75 (height 4.5, so spans 1.5–6); rings at y=2.2/2.8/3.3; crystals at y=1.9/2.55 | Stem y=5.0 (height 2.0, spans 4.0–6.0 = ceiling-anchored); rings at y=4.0/4.45/4.8; crystals at y=3.75/4.25 | Chandelier was rendering as a floor cake-stand. Now actually hangs from the ceiling medallion. Light intensity also dialed 1.8→1.4 since walls are darker now. |

### Files Touched

- `games/wicked-tycoon/index.html` — only file changed
- Sections edited: `_spawnBuyPad` (~L1130), `update()` animation loop (~L1295), `buildWorld` interior branch (~L890), `buildInteriorRoom` window/glow lights (~L1068), `glv2Chandelier` (~L2071)

### What Was Intentionally NOT Changed

- Bed geometry — code inspection shows correct silhouette (frame + arched headboard + footboard + 4 legs). Visibility issue was lighting, not geometry. Re-evaluate after seeing iteration-1 build live.
- Wand stand — pedestal/dome/wand all correctly stacked y=0.05 → y=1.93 with hemisphere dome at y=1.18. Same lighting note applies.
- Fireplace — surround box + mantel + 9-sphere flame grid + firebox already match spec. Lighting fix should let it read.
- Per-piece scale or zone positions — no `pos:` values in the buildings array touched. All 44 piece coordinates unchanged.
- Save schema, world key, mailbox economy, home-page registry — untouched.

### Acceptance Tests for Iteration 1

1. Cold-load Glinda's Bubble Palace on iPad Safari with no save data → all 44 pads visible, but only ~3–5 price labels at any one time depending on player position.
2. Walking around the room reveals labels naturally as you approach pads; far-away pads show as glowing pink discs only.
3. Walls visibly blush rose, not white.
4. Buy the Grand Chandelier (`💎 1500✦`) → it appears hanging near the ceiling, not on the floor.
5. Buy the Wand Stand (`🪄 8000✦`) → pulsing pink light still works (animation loop unchanged).
6. Buying any item still removes its pad with the existing spring spawn animation (untouched).
7. No regressions to other 3 worlds (Elphaba/Shiz/Emerald City use the non-interior branch — unaffected).

### Known Follow-ups (Not in This Iteration)

- If walls still read white after lighting reduction, may need to reduce window emissiveIntensity on the pane material itself (currently 0.55).
- Bed silhouette readability — verify with screenshot after iteration 1; if still unclear, add a thin dark outline or boost mattress contrast.
- Fireplace should glow warmer at night — possibly add subtle flicker via PointLight intensity sin in update loop.

### Commit

[`8b30374`](https://github.com/dhensley92/glitterbomb-garden/commit/8b30374) — `feat: Glinda v2 iteration 1 — perf, label gating, lighting, chandelier`. 41 insertions, 24 deletions, 1 file. Live on Cloudflare ~60s after push.

