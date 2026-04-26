---
project: Glitterbomb Garden
title: Glinda's Bubble Palace — World Redesign (v2)
status: shipped
designer: Elphaba
developer: Fiyero
qa: Boq
deploy: Glinda
created: 2026-04-25
shipped: 2026-04-25
commit: 2866df8
handoff: Fiyero
game-file: /Users/danahensley/Desktop/glitterbomb-garden/games/wicked-tycoon/index.html
live-url: https://glitterbomb-garden.pages.dev
---

# Glinda's Bubble Palace — Interior World Design

---

## VIBE

You spawn into silence. The room is vast, rose-gold, and completely empty — arched windows throw warm amber light across bare parquet floors. The walls are pale blush with Art Deco plasterwork trim. It feels like stepping into a fairy tale before the fairy arrived. Then you start buying, and piece by piece, Glinda's world assembles itself around you. By the time the last item appears — the wand stand glowing pink in the center of the room — you're standing inside the Wicked movie set. That's the goal. Not a pink game room. The actual room.

---

## Core Experience

The player spawns inside an empty version of Glinda's dorm room from the 2024 Wicked film. The room shell (walls, floor, ceiling, windows, architectural trim) is always present — it is not purchased. 44 glowing buy pads sit exactly where each furniture piece and decoration will appear. Walk to a pad, see the item name and cost floating above it, step on it, the piece materializes in place. Income ticks up with each purchase. The room fills from bare bones to fully furnished movie-accurate glory.

---

## Anti-Requirements

- NOT a pink box with colored cubes inside it
- NOT abstract or symbolic — every piece should read as what it is
- NOT hover-dependent — iPad touch only
- NOT generic tycoon pads scattered randomly — each pad is placed where its item will live
- NOT all unlocked sequentially by position — grouped by room zone (bed area, vanity area, etc.)

---

## Room Shell (Always Present — Not Purchased)

### Floor
- Parquet hardwood, warm honey-gold (0xC8A05A)
- Herringbone pattern using alternating flat geometry strips
- Slight gloss

### Walls
- Four walls, pale blush-rose (0xF2D4CC)
- Art Deco raised plasterwork trim along top edge — white (0xFFF5F0), extruded bands
- Wainscoting along bottom third — slightly deeper rose (0xE8C4BA)
- Two tall arched windows on far wall — amber emissive panes (0xFFD4A0)

### Ceiling
- High, pale ivory (0xFFF8F5)
- Central medallion mount point for chandelier
- Art Deco geometric border trim near edges

### Architecture
- Room: ~24 units wide × 20 units deep × 6 units tall
- Door archway on one side wall (decorative)
- Skirting boards along floor edges

---

## The 44 Unlock Pieces

### ZONE 1 — FOUNDATION (buy first)

| # | Name | Emoji | Cost | Income/min | Geometry |
|---|------|-------|------|------------|----------|
| 1 | Rose Petal Rug | 🌸 | 0 | 80 | Large oval flat plane, deep rose 0xD4507A |
| 2 | Ivory Side Rug | 🤍 | 200 | 120 | Smaller rectangle, cream 0xFFF0E8, pink border |
| 3 | Lace Curtains (Left) | 🪟 | 400 | 180 | Tall thin plane, translucent white, left window |
| 4 | Lace Curtains (Right) | 🪟 | 400 | 180 | Mirror of left |
| 5 | Velvet Drapes (Left) | 🎀 | 800 | 280 | Tall thick panels, deep pink 0xC4407A, over left window |
| 6 | Velvet Drapes (Right) | 🎀 | 800 | 280 | Mirror of left |

### ZONE 2 — LIGHTING

| # | Name | Emoji | Cost | Income/min | Geometry |
|---|------|-------|------|------------|----------|
| 7 | Grand Chandelier | 💎 | 1500 | 500 | Tiered torus rings, crystal sphere drops, warm emissive 0xFFE4A0, ceiling-mounted |
| 8 | Wall Sconce (Left) | 🕯️ | 600 | 200 | Ornate bracket + flame cylinder, amber emissive, left wall |
| 9 | Wall Sconce (Right) | 🕯️ | 600 | 200 | Mirror of left |
| 10 | Candelabra (Floor) | 🕯️ | 900 | 300 | Floor-standing 5-arm, silver 0xC0C0C0, wax drip geometry |
| 11 | Bedside Lamp | 🌙 | 500 | 160 | Small table lamp, pink shade, warm point light |

### ZONE 3 — BED AREA

| # | Name | Emoji | Cost | Income/min | Geometry |
|---|------|-------|------|------------|----------|
| 12 | Bed Frame | 🛏️ | 2000 | 700 | Tall arched headboard box, footboard, rose-gold 0xD4A0A0 |
| 13 | Mattress & Linens | 🤍 | 800 | 260 | White puffed box sitting on frame |
| 14 | Pink Duvet | 💕 | 600 | 200 | Soft pink 0xFFB8D4 slightly raised plane draped over mattress |
| 15 | Throw Pillows | 🌸 | 400 | 140 | 4 small cubes, varying pinks and cream, head of bed |
| 16 | Canopy Frame | 👑 | 1800 | 600 | 4 thin posts from bed corners meeting canopy ring at top |
| 17 | Canopy Silk | 🎀 | 1200 | 400 | 4 sheer pink panels 0xFFD0E8 hanging from canopy ring, opacity 0.7 |
| 18 | Bed Skirt | 🌸 | 300 | 100 | Thin ruffle plane around bed base perimeter, rose |

### ZONE 4 — VANITY AREA

| # | Name | Emoji | Cost | Income/min | Geometry |
|---|------|-------|------|------------|----------|
| 19 | Vanity Table | 💄 | 2200 | 750 | Ornate desk, curved legs, rose-gold 0xD4A060, drawer fronts with knobs |
| 20 | Vanity Mirror | 🪞 | 1600 | 550 | Tall oval gilded frame 0xD4A030, reflective plane inside |
| 21 | Vanity Stool | 💺 | 700 | 240 | Round tufted cushion, pink 0xFFB0CC, thin gold legs |
| 22 | Perfume Collection | 🧴 | 400 | 140 | 5-6 small cylinders/spheres, varying heights, pink/gold |
| 23 | Makeup Brushes | 💋 | 200 | 70 | Small cylinder cluster in rose-gold cup |
| 24 | Hand Mirror | 🪞 | 250 | 90 | Small oval lying flat on vanity surface, gilded edge |
| 25 | Jewellery Stand | 💍 | 500 | 170 | Tiered T-bar stand 0xD4A030, tiny decorative ring/necklace boxes |

### ZONE 5 — SEATING

| # | Name | Emoji | Cost | Income/min | Geometry |
|---|------|-------|------|------------|----------|
| 26 | Chaise Lounge | 🛋️ | 3000 | 1000 | Elongated curved seat, rolled arm one end, deep rose velvet 0xC04070, gold legs |
| 27 | Armchairs (×2) | 💺 | 1200 | 400 | Rounded high-back chairs, blush 0xF0B0C8, carved wooden legs 0x8B5E3C |
| 28 | Pouf Ottoman | 🌸 | 500 | 170 | Round squat cylinder, tufted pink 0xFF90B8 |

### ZONE 6 — STORAGE

| # | Name | Emoji | Cost | Income/min | Geometry |
|---|------|-------|------|------------|----------|
| 29 | Wardrobe | 👗 | 4000 | 1300 | Tall wide cabinet, ornate door panels, rose-gold hardware, pale pink 0xF5D8D0 |
| 30 | Hatbox Tower | 🎩 | 600 | 200 | Stack of 4 round boxes, varying pink shades, ribbon bows |
| 31 | Luggage Trunk | 🧳 | 700 | 240 | Vintage trunk, blush with gold corner brackets |
| 32 | Bookshelf | 📚 | 1100 | 380 | Ornate shelving, books in pink/cream/gold spines |
| 33 | Display Cabinet | 💎 | 2500 | 850 | Glass-front curio cabinet, gold frame, treasures on shelves |

### ZONE 7 — DECOR & BOTANICALS

| # | Name | Emoji | Cost | Income/min | Geometry |
|---|------|-------|------|------------|----------|
| 34 | Rose Bouquet (Large) | 🌹 | 800 | 270 | Vase + sphere blooms, deep pink/red, green stems |
| 35 | Rose Bouquet (Small) | 🌸 | 400 | 140 | Smaller version for vanity |
| 36 | Potted Orchid | 🌺 | 600 | 200 | White orchid blooms on spike, gold-rim pot, window sill |
| 37 | Ivy Garland | 🌿 | 350 | 120 | Draping vine along headboard top, small leaf planes |
| 38 | Wall Art — Portrait | 🖼️ | 1400 | 470 | Ornate gold frame, canvas plane, pink silhouette inside |
| 39 | Wall Art — Floral | 🌸 | 900 | 300 | Smaller frame, botanical print style |
| 40 | Decorative Clock | 🕐 | 700 | 240 | Ornate round clock, gold case, roman numerals |

### ZONE 8 — FINISHING TOUCHES (final unlocks)

| # | Name | Emoji | Cost | Income/min | Geometry |
|---|------|-------|------|------------|----------|
| 41 | Side Tables (×2) | 🪑 | 800 | 270 | Small round pedestal tables, rose-gold, marble-look top 0xF5F0EC |
| 42 | Fireplace Surround | 🔥 | 5000 | 1600 | Ornate mantelpiece, white with gold inlay, particle flame inside firebox |
| 43 | Mantle Décor Set | ✨ | 1000 | 340 | Candlesticks + small vase + clock on mantle surface |
| 44 | Glinda's Wand Stand | 🪄 | 8000 | 2500 | Tall elegant pedestal, glass dome, wand inside with pulsing pink PointLight 0xFF80FF |

---

## Color Palette

| Name | Hex | Usage |
|------|-----|-------|
| Blush Rose | `#F2D4CC` | Walls |
| Warm Parquet | `#C8A05A` | Floor |
| Deep Rose Velvet | `#C04070` | Chaise, drapes |
| Rose-Gold Metal | `#D4A060` | Furniture hardware |
| Fairy Gold | `#D4A030` | Mirrors, frames |
| Petal Pink | `#FFB8D4` | Bedding, soft furnishings |
| Sheer Pink | `#FFD0E8` | Canopy silk |
| Cream | `#FFF5F0` | Ceiling, trim |
| Warm Amber | `#FFD4A0` | Window light, lamp glow |

---

## Fiyero Implementation Notes

- Room shell: inside-out BoxGeometry OR 5 separate planes (floor + 4 walls) + ceiling plane
- Buy pads: flat CylinderGeometry, pink emissive 0xFF80C0, price label floating above as sprite
- On purchase: pad disappears, piece appears with scale animation 0→1 over 0.4s with slight overshoot (spring feel)
- Canopy silk: 4 tall thin planes, opacity 0.7, MeshStandardMaterial side=DoubleSide
- Chandelier: 2–3 TorusGeometry rings stacked + SphereGeometry crystal drops on thin CylinderGeometry stems
- Fireplace flame: particle system, orange/red palette, confined to firebox opening
- Wand glow: PointLight inside dome, pink 0xFF80FF, intensity sinusoidal pulse
- Save key: `wicked_glinda_v2` (new key — do not reuse old glinda_bubble save)
- Spawn point: center of room facing toward windows
- Income per piece is additive — total room income = sum of all owned pieces

---

## Documentation Update Protocol

After each build pass, Fiyero updates this file:
- Mark each item: `planned` → `built` → `adjusted`
- Note geometry deviations from spec
- Record final cost/income if changed

Morrible audits after each pass before handing to Boq.
