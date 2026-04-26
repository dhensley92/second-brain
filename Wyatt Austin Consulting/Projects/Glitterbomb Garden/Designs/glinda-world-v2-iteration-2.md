---
project: Glitterbomb Garden
title: Glinda World v2 — Iteration 2 (Founder Feedback)
status: shipped
priority: high
parent-spec: glinda-world-v2.md
parent-iteration: glinda-world-v2-iteration-1.md
author: Founder (Dana) — captured by Wizard
created: 2026-04-26
shipped: 2026-04-26
commit: bf98803
path-taken: A (direct patch by Wizard)
build-log: Builds/glinda-world-v2-build.md (Iteration 2 section)
---

# Glinda World v2 — Iteration 2

After playing iteration 1 (`8b30374`), founder reported: walls went too dark (overcorrected), labels still cluster when walking to room edges, room still feels cartoonish/boxy, requested more buy buttons and double income.

---

## Issue 4 — Lighting overcorrected (walls now brown/muddy, were white before)

### Symptom
Iteration 1 dialed all interior lights down to fix bleached white walls. Result swung too far — walls now render as muddy brown.

### Required Fix
Find middle ground between iter-0 (too bright) and iter-1 (too dark).

### Tuned Values
| Light | Iter-0 | Iter-1 | Iter-2 (final) |
|-------|--------|--------|---------------|
| AmbientLight intensity | 0.8 | 0.42 | **0.62** |
| AmbientLight color | 0xFFF0E8 | 0xFFE8DC | **0xFFEFE0** |
| Fill DirectionalLight | 0.5 | 0.28 | **0.42** |
| Window PointLight ×2 | 0.9 | 0.45 | **0.6** |
| Room glow PointLight | 0.4 | 0.18 | **0.28** |

---

## Issue 5 — Label clutter still happens at room edges

### Symptom
Iter-1's radius-based gating (show within 6 units) works near room center, but when player walks to a wall the camera pulls back further and 6+ pads fall inside the radius simultaneously, clustering labels in screen-space again.

### Required Fix
Switch from **radius-based** to **count-based** gating: always show price labels on the closest N pads regardless of distance.

### Implementation
- Each frame, compute squared distance from player to every buy pad
- Sort ascending
- `priceSprite.visible = true` for the closest **3**, false for the rest
- Animate (sprite bob, rim scale) only the visible 3

### Acceptance
- From any camera angle, exactly 3 labels visible (or fewer if total pads remaining < 3)
- Walking around naturally cycles which 3 are visible
- Cost per frame is constant regardless of pad count

---

## Issue 6 — Room still feels cartoonish / boxy / lacking detail

### Symptom
Pieces are built from primitive Three.js shapes (`BoxGeometry`, `CylinderGeometry`, `SphereGeometry`). They read as Lego/Roblox-blocky, not Wicked-film realistic.

### Honest Assessment for Founder
True photorealism (PBR materials, normal maps, baked lighting, glb model imports) is a different project tier — would require external 3D models, texture authoring, and LOD pipelines. **Not achievable inside one HTML file.**

What IS achievable inside the existing constraints:
1. **Add visual density** — more small objects in the room break up the "Lego" read because real rooms are full of stuff
2. **Detail upgrade hero pieces** — replace primitive sub-meshes with composed assemblies (chain links instead of plain stems, candle arms instead of plain rings, octahedron crystals instead of spheres)
3. **Better material variation** — boost metalness/roughness contrast between metal/wood/glass/fabric

### Iteration 2 Approach: Hero Upgrade as Proof-of-Concept
Upgrade ONE hero piece (the Grand Chandelier) as a benchmark. If the look feels right, apply same treatment to other heroes (bed, vanity, wand stand, fireplace) in iteration 3.

### Chandelier Upgrade Detail
**Before** (iter-1):
- Plain cylindrical stem
- 3 plain rings
- Sphere "crystal" drops (look like beads)

**After** (iter-2):
- 6 alternating-orientation chain links from ceiling to body
- Top dome cap where chain meets body
- 3 tiered rings + 6 vertical struts per tier
- 8 curved candle arms each with: gold cup + wax candle + emissive flame
- Octahedron crystals (faceted, transparent, slight metalness) replacing spheres
- 2 layers of outer drops (12 + 12 small) + 8 mid drops + 1 center pendant
- Total sub-meshes: from ~30 to ~110

---

## Issue 7 — Founder request: more buy buttons

### Required Fix
Add additional buyable pieces. Targets dual goal: more interaction + more visual density (helps Issue 6).

### Added — Zone 9: Keepsakes (8 new pieces, 44 → 52 total)

| Piece | Emoji | Cost | Income | Position | Build |
|-------|-------|------|--------|----------|-------|
| Tea Set | 🫖 | 350 | 240 | [3, 0, -1] | `glv2TeaSet` |
| Music Box | 🎵 | 800 | 540 | [-4, 0, 6] | `glv2MusicBox` |
| Glinda's Diary | 📖 | 200 | 140 | [-7, 0, 4.5] | `glv2Diary` |
| Photo Frames | 🖼️ | 300 | 200 | [-5, 0, -2] | `glv2PhotoFrames` |
| Crystal Decanter | 🍾 | 600 | 400 | [10.5, 0, 0.5] | `glv2Decanter` |
| Lavender Bouquet | 💜 | 250 | 180 | [4, 0, 5.5] | `glv2Lavender` |
| Pink Slippers | 🥿 | 180 | 120 | [3, 0, 8] | `glv2Slippers` |
| Gilded Bird Cage | 🐦 | 1100 | 760 | [-3, 0, 8.5] | `glv2BirdCage` |

**Total new income/min added: 2,580**

---

## Issue 8 — Founder request: double income across all 44 original pieces

### Required Fix
2x every `income:` value in the existing `glinda_v2.buildings` array (only — other worlds untouched).

### Implementation
Python regex script applied to the buildings array between `glinda_v2: {` and `emerald_city: {`. Doubled 44 income values in one pass.

### Verification
- Rose Petal Rug: 80 → 160 ✓
- Wand Stand: 2500 → 5000 ✓
- Other worlds (elphaba/shiz/emerald_city) untouched ✓

### Total Pre-Iteration 2 Income/min (all 44 built): ~6,950
### Total Post-Iteration 2 Income/min (all 52 built): ~16,480

---

## Out of Scope for This Iteration

- Detail upgrade on bed, vanity, wand stand, fireplace (iter-3 candidate)
- Texture imports / external 3D models (different project tier)
- Other worlds (Elphaba, Shiz, Emerald City)
- Home page changes
- Save schema changes (existing `wicked_glinda_v2` saves remain compatible — old saves still work, new pieces show as unbought pads)

---

## Acceptance Tests for Iteration 2

1. Cold-load → walls visibly blush rose, neither white nor brown
2. Stand at room center → 3 closest labels visible
3. Walk to a back corner → still 3 labels visible (the 3 closest to your new position)
4. All 8 new keepsake pieces appear as glowing pads at scene start (52 pads total now)
5. Buying any piece doubles the per-minute income vs. iter-1
6. Buy the Grand Chandelier — should now show chain links, candle arms with flames, and faceted crystal drops (not just spheres on rings)
7. No console errors on iPad Safari

---

## Decision Pending for Iteration 3 (if needed)

After playtest:
- Does the chandelier feel "less boxy"? If yes → apply same treatment to bed, vanity, wand stand, fireplace.
- Are 52 pads enough or want more?
- Any specific piece reading wrong?
