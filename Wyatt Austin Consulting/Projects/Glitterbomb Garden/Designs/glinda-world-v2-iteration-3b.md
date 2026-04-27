---
project: Glitterbomb Garden
title: Glinda World v2 — Iteration 3b (Coherence Fixes)
status: shipped
priority: high
parent-spec: glinda-world-v2.md
parent-iteration: glinda-world-v2-iteration-3a.md
author: Founder (Dana) — captured by Wizard
created: 2026-04-27
shipped: 2026-04-27
commit: a2ec7cf
path-taken: A (direct patch by Wizard)
---

# Glinda World v2 — Iteration 3b

After iteration 3a (textures + 3D player) shipped, founder shared inspiration screenshots from the Wicked dorm room and reported three coherence issues with the live build. Pieces were *present*, but didn't *make sense* together.

---

## Issue 9 — Bed pieces don't compose into a bed

### Symptom (founder)
> "The bed is still not aligned"

### Root Cause
Each bed-related piece in `glinda_v2.buildings` has its own `pos: [x, 0, z]` for its buy pad — and each piece's geometry is built relative to that pad. The 7 bed pieces' pads were 2–3 world units apart, so the geometry materialized 2–3 units apart too. Result: a frame here, a mattress over there, a duvet floating elsewhere — never one coherent bed.

### Fix
Added private helper `_glv2BedSub(g, dx, dz)` that wraps each bed piece's geometry in a sub-group offset to the shared bed center `[7, 0, 5.5]`. Buy pads stay at their distinct positions (so the player walks to different spots to buy each piece), but the geometry materializes at one location.

| Pad | Pad position | Sub-group offset |
|-----|--------------|------------------|
| Bed Frame | `[7, 0, 5.5]` | `(0, 0, 0)` |
| Mattress | `[7, 0, 7.5]` | `(0, 0, -2)` |
| Duvet | `[5, 0, 7.5]` | `(+2, 0, -2)` |
| Pillows | `[5, 0, 5.5]` | `(+2, 0, 0)` |
| Canopy Frame | `[9, 0, 5.5]` | `(-2, 0, 0)` |
| Canopy Silk | `[9, 0, 7.5]` | `(-2, 0, -2)` |
| Bed Skirt | `[10.5, 0, 6.5]` | `(-3.5, 0, -1)` |

### Bed Detail Upgrade (while I was in there)
- Tufted upholstered headboard with 9 button rivets in 3×3 grid (was plain pink box)
- Arch crown moulding above headboard
- Footboard with carved top edge
- 4 turned legs (slightly tapered top vs. bottom radius)
- Mattress: quilted center seam
- Duvet: folded over edge at foot of bed
- Pillows: 3 accent at front + 2 large sleeping pillows propped at headboard (was 4 generic in a row)
- Canopy: post finials + ceiling silk panel + opacity dropped 0.7 → 0.55 so room behind shows through
- Bed skirt: 4 pleated side panels around perimeter (was 1 flat ground plane)

---

## Issue 10 — Tabletop items floating on bare floor

### Symptom (founder)
> "Random things all over the dorm room.. some of it doesn't make sense, it's floating in air or just a teapot sitting on the ground"

### Root Cause
The Zone 9 keepsakes (added in iter-2) were spawned with their geometry sitting at floor level. A teapot at y=0.6 in the middle of the parquet looks like dorm-room debris, not a curated dorm.

### Fix
Added `_glv2Pedestal(g, opts)` helper that drops a small side-table or stool *under* an item so it reads as "on a surface" instead of floating. Round or square top, splayed pedestal post, optional gold/wood material.

| Item | Now sits on |
|------|-------------|
| Tea Set | Round white side-table pedestal |
| Music Box | Square velvet stool (deep rose) |
| Glinda's Diary | Small wood writing desk |
| Photo Frames | Small wood dresser top |
| Crystal Decanter | Gold bar cart top |
| Lavender Bouquet | Tall slim blush nightstand |
| Pink Slippers | (unchanged — slippers belong on the floor) |
| Gilded Bird Cage | (unchanged — already had its own pedestal post) |

Each item's existing geometry was lifted to sit on top of its new pedestal at the correct Y.

---

## Issue 11 — Wardrobe reads as a featureless yellow box

### Symptom
In screenshot, the wardrobe at `[10.5, 0, -4]` shows up as a tall pink-yellow rectangle. Even with the panel detail and divider that were already in the code, the silhouette is so basic it doesn't say "wardrobe."

### Root Cause
Old geometry: 1 body box + 1 divider + 2 thin recessed panels + 2 spherical knobs + 1 thin crown. Total: 7 sub-meshes with no real depth or carving language.

### Fix — Rebuilt Wardrobe (now ~22 sub-meshes)
- Deeper carcass body (depth 0.72 → 0.85) so doors can sit proud
- 2 paneled doors with **raised** inner panels (top + bottom) like real cabinet doors
- Brass vertical handles with rosette backplates (top + bottom)
- Center seam where the doors meet
- Stepped cornice at top: cornice + cornice-top + crown band
- Carved finial orb centered on top
- Plinth base + 4 carved cylindrical feet
- Side detail panel lines along the body's edges

---

## What Was NOT Touched This Iteration

- Fireplace silhouette — left for next iteration if still feels weak
- Other Zone 1–8 pieces — most read fine, focused tokens on the 3 biggest complaints
- Other 3 worlds — Glinda only
- Save/economy/spawn — untouched
- Procedural textures (parquet, wallpaper, marble) — kept from iter-3a
- 3D player character — kept from iter-3a

---

## Acceptance Tests for Iter-3b

1. Buy all 7 bed pieces in any order — they assemble into ONE coherent bed at world `[7, 0, 5.5]`, not 7 scattered objects.
2. Bed reads as a tufted four-poster from across the room (without label).
3. Tea Set is sitting on a small round table, not on the parquet floor.
4. Music Box is on a velvet stool. Diary is on a writing desk. Photo Frames are on a dresser top. Decanter is on a gold cart. Lavender is on a tall nightstand. None floating mid-air.
5. Wardrobe reads as a furniture piece with doors, handles, cornice, and feet.
6. Frame rate still ≥30fps on iPad with all 52 pieces built.

---

## Reference Material from Founder

The founder shared photos from the Wicked dorm room as inspiration. Key elements seen in the references that inform future iterations:
- Stacked vintage **trunks** in pink/coral leather with brass corners (we have Hatbox Tower + Trunk — could enhance)
- **Hatboxes** stacked on top of trunks (we have)
- Antique **gramophone** (potential new piece)
- Carved **chaise lounge** with rolled arms (we have plain chaise — could detail upgrade)
- **Vanity** with multiple framed mirrors and lit bulbs (we have one mirror)
- **Tufted headboard** bed (✅ now in iter-3b)
- Real **fireplace** with hearth opening (✅ marble in iter-3a, hearth could deepen)
- Layered **rugs** (we have 2)
- Chunky **armoire/wardrobe** (✅ now in iter-3b)
- Stained-glass **windows** (current windows are plain amber)

---

## Decision Pending After Playtest

If still cartoonish after iter-3b:
- **Detail-upgrade more pieces** the same way (chaise, vanity, bookshelf, fireplace)
- **Add reference-photo-specific pieces**: gramophone, layered trunk stack, stained-glass window panes
- **Consider GLB model imports** for one or two hero pieces (gramophone, vanity)

If composition is now reading correctly:
- Move on to other worlds (Elphaba's room, Shiz library)
- Return to Glinda only for explicit polish requests
