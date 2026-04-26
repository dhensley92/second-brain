---
project: Glitterbomb Garden
build: Glinda World v2 — Bubble Palace
task: WYA-19
builder: Fiyero
date: 2026-04-26
status: shipped-iteration-1
iterations:
  - { date: 2026-04-25, commit: 2866df8, by: Fiyero, scope: initial 44-piece build }
  - { date: 2026-04-26, commit: pending,  by: Wizard (direct patch), scope: founder feedback — perf, lighting, chandelier }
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
