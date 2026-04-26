---
project: Glitterbomb Garden
title: Glinda World v2 — Iteration 1 (Founder Feedback)
status: shipped
priority: high
parent-spec: glinda-world-v2.md
author: Founder (Dana) — captured by Wizard
created: 2026-04-26
shipped: 2026-04-26
path-taken: A (direct patch by Wizard)
build-log: Builds/glinda-world-v2-build.md (Iteration 1 section)
handoff: Founder playtest (live)
---

# Glinda World v2 — Iteration 1

After playing the live build at https://glitterbomb-garden.pages.dev → Wicked Tycoon → Glinda's Bubble Palace, the founder has identified three categories of issues. The build is **closer but not shipping-quality yet**.

---

## Issue 1 — Performance is bad at start, improves as you build

### Symptom
Frame rate is sluggish on initial load and gradually speeds up as items are purchased. By the time the room is half-built it feels normal.

### Root Cause
`allPadsVisible: true` causes all 44 buy pads to spawn at scene-load. Each pad currently has:
- pad mesh + emissive rim mesh
- floating sprite label
- pulsing PointLight
- per-frame `Math.sin` animations (label bob, rim scale, light intensity)

Total at start: **~132 animated objects + 44 dynamic PointLights** running at 60fps. iPads cap dynamic lights hard, and every additional point light costs.

### Required Fix
- Remove the per-pad PointLight entirely — replace with emissive material + 1–2 ambient room lights only
- Animate at most the **3 nearest pads** to player, not all 44 (cap the per-frame sin work)
- Lazy-create sprite labels only for nearby pads (see Issue 2)

### Acceptance
- Cold load to playable < 1.5s on iPad Safari
- Stable 60fps with 0 / 44 built (worst case)
- No frame-rate improvement noticeable as items are purchased

---

## Issue 2 — Label clutter (all 44 price cards visible at once)

### Symptom
Stepping back from the room shows all 44 black price cards stacked on top of each other in screen space — an unreadable wall of overlapping labels.

### Root Cause
Every buy pad's sprite label renders at all times regardless of player distance. The design doc intent ("see the item name and cost floating above it") means **the one you're near**, not all of them.

### Required Fix
- Show price label only when player is within **~5 units** of the pad
- OR fade label opacity with distance (full at ≤4 units, 0 at ≥8 units)
- Pads themselves stay visible (the glowing pink discs), only the floating cards gate by distance

### Acceptance
- From spawn point you should see at most 3–5 labels visible at once (the closest pads)
- Walking around the room reveals labels naturally as you approach pads
- No screen-space label pileup at any camera angle

---

## Issue 3 — Geometry alignment & visual fidelity

### Symptom (from 44/44 built screenshot)
The fully-built room does not read as Glinda's dorm room. Pieces look like primitive blocks rather than recognizable furniture.

### Specific Geometry Problems

| Piece | Current | Expected |
|-------|---------|----------|
| Grand Chandelier | Sitting on floor like a cake stand | Hanging from ceiling, Y=5.5+, attached to medallion |
| Bed Frame + Mattress + Duvet | Vertical pink slabs, no bed silhouette | Horizontal bed shape with arched headboard, footboard |
| Canopy Frame | Posts visible but no bed beneath | Posts only meaningful WHEN bed exists — and canopy ring at top |
| Wand Stand | Bare vertical pole | Pedestal base + glass dome on top + wand inside dome |
| Fireplace Surround | Dark rectangles on wall | Ornate mantelpiece shape with firebox opening |
| Velvet Drapes | Tall floating pink blocks not over windows | Draped over the arched window cutouts |
| Lace Curtains | Same — floating blocks | Sheer panels behind drapes |
| Vanity Mirror | Not visible / blends in | Tall oval gilded frame |
| Wall Art | Plain rectangles | Gold ornate frame around canvas |

### Lighting Problem
Walls render pure white. They should be blush rose `0xF2D4CC`. The room glow PointLight (`0.4` intensity) plus two window lights (`0.9` each) plus chandelier emissive plus 44 pad lights = **scene is over-lit and washed out**. Need to dial total scene exposure down ~40%.

### Required Fix
- Reduce ambient + room glow intensity to make blush walls actually read as blush
- Verify each piece's `position.y` is anchored correctly (chandelier ceiling, bed pieces stacked at correct heights, wand stand pieces stacked)
- Verify scale: pieces shouldn't be larger than their pad — currently many look 2–3x oversized
- Add silhouette geometry: the bed needs a clearly horizontal mattress + headboard plane, the fireplace needs a mantle "U" shape with hearth opening

### Acceptance
- Walls visibly blush rose, not white
- Bed reads as a bed from across the room (without label)
- Chandelier hangs from ceiling, swings if possible
- Wand stand: dome + wand recognizable
- Fireplace: clearly a fireplace, not a wall hanging

---

## Out of Scope for This Iteration

- Adding new items beyond the 44
- Changing the cost / income economy
- Touching the home page
- Other worlds (Elphaba, Shiz, Emerald City)

---

## Reference Material

- Spec: `Designs/glinda-world-v2.md`
- Current build: `Builds/glinda-world-v2-build.md`
- Live: https://glitterbomb-garden.pages.dev → Wicked Tycoon 3D → Glinda's Bubble Palace
- Code: `/Users/danahensley/Desktop/glitterbomb-garden/games/wicked-tycoon/index.html`
  - Performance fixes: lines ~1100–1320 (animation loop, buy pad spawning)
  - Geometry fixes: lines ~1980–2600 (the `glv2*` builder functions)
  - Room lighting: lines ~1067–1075 (window lights + room glow)

---

## Decision Pending

Founder to choose:
- **Path A (direct patch by Wizard):** ~30 min, deploys today
- **Path B (full agent pipeline):** Morrible → Elphaba → Fiyero → Boq → Glinda. ~1–2 days with rate limits.
