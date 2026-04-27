---
project: Glitterbomb Garden
title: Glinda World v2 — Iteration 3c (Vanity Composition + Hollywood Mirror)
status: shipped
priority: high
parent-spec: glinda-world-v2.md
parent-iteration: glinda-world-v2-iteration-3b.md
author: Founder (Dana) — captured by Wizard
created: 2026-04-27
shipped: 2026-04-27
commit: a07964a
path-taken: A (direct patch by Wizard)
---

# Glinda World v2 — Iteration 3c

After iter-3b shipped (bed assembly + tabletop pedestals + wardrobe), the founder reviewed the live build and pointed at the vanity area as the next big problem — same composition issue the bed had — and shared more reference photos showing the iconic 3-panel Hollywood-bulb dressing mirror that's the visual centerpiece of the Wicked dorm.

> "the placement of the vanity and table and stool is not right.. We keep getting better with every iteration! So the bed looks good, we still have a ton of floating things or just absolutely random things. This needs to feel like a dorm room and make sense.. some of this doesnt make sense. I want it to be way more extravagant and over the top just like Glinda and Elphaba's dorm from the first movie."

---

## Issue 12 — Vanity area scattered (same root cause as bed)

### Symptom
The 7 vanity-related pieces (Vanity Table, Vanity Mirror, Vanity Stool, Perfume Collection, Makeup Brushes, Hand Mirror, Jewellery Stand) each had their own buy pad at their own `pos:[]`, and their geometry was built relative to that pad. Result: a table here, a mirror floating 2.5 units away, a stool 2.5 units in another direction, perfume bottles at the wall, etc. — never one cohesive vanity setup.

### Fix
Added `_glv2VanitySub(g, dx, dz)` helper. Each vanity piece wraps its geometry in a sub-group offset to the shared vanity center `[-7, 0, 3]`. Buy pads stay at distinct positions (so the player walks to different spots to buy each piece), but the geometry materializes as one vanity.

| Pad | Pad position | Sub-group offset |
|-----|--------------|------------------|
| Vanity Table | `[-7, 0, 3]` | `(0, 0, 0)` (anchor) |
| Vanity Mirror | `[-9.5, 0, 3]` | `(+2.5, 0, 0)` (sits on table back) |
| Vanity Stool | `[-6.5, 0, 0.5]` | `(-0.5, 0, 2.5)` (in front of table) |
| Perfume Collection | `[-10.5, 0, 1]` | `(+3.5, 0, 2)` (on table, left) |
| Makeup Brushes | `[-10.5, 0, 3.5]` | `(+3.5, 0, -0.5)` (on table, center back) |
| Hand Mirror | `[-10.5, 0, 5.5]` | `(+3.5, 0, -2.5)` (on table, right) |
| Jewellery Stand | `[-9, 0, 0.5]` | `(+2, 0, 2.5)` (on table, front-right) |

---

## Issue 13 — The vanity mirror was the wrong piece entirely

### Symptom
Old mirror was a plain oval gilded frame. The reference photos all show a **3-panel Hollywood dressing mirror with bulbs around every edge** — that's THE iconic piece in Glinda's vanity setup.

### Fix — Rebuilt as Hollywood Bulb-Lit Dressing Mirror
- 3 panels: left wing + tall center + right wing, both wings angled inward (`rotation.y = ±0.32 rad`)
- Rose-gold frame + gold inner liner on each panel
- Mirror plane (high-metalness `MeshStandardMaterial`) inside each panel
- **Vertical bulb strips** along left and right of each panel (~15-18 bulbs total) — emissive yellow spheres in tiny brass sockets, positioned with proper angle math so they sit flush on the rotated wing panels
- Decorative finial sphere on top of each panel
- Single warm `PointLight` (intensity 0.55, range 5) to amplify the bulb glow on surrounding vanity surface

This makes the vanity area the visual centerpiece of the room when bought, matching the reference photos.

---

## Issue 14 — Vanity Table itself was too small/plain

### Old
2.0 wide × 1.0 deep, 2 thin drawer fronts, 4 plain cylinder legs.

### New
- 2.4 wide × 1.2 deep
- **Drawer bank**: 2 columns × 2 drawers each (4 drawers total) with gold borders + brass ring pulls
- **Carved apron** between drawer banks (creates a proper kneehole)
- **4 turned legs** with gold foot caps
- **Gold inlay strip** along the top edge

---

## Issue 15 — Vanity Stool was just a plain pink puck

### Old
Cylinder cushion + 4 plain legs.

### New
- Tufted cushion with 6 button rivets (5 in flower pattern + 1 center)
- Skirt around the cushion
- 4 turned tapered legs
- Brass/gold legs (was plain cylinder)

---

## Issue 16 — Vanity tabletop items were boring

Each item now also gets a small upgrade since they all sit on the same surface together:

- **Perfume Collection**: 5 bottles arranged in a circle on a gold tray (was a row of 5)
- **Makeup Brushes**: gold cup with 5 colored bristle brushes (was no surface)
- **Hand Mirror**: lying flat with handle, plus a tassel detail
- **Jewellery Stand**: T-bar with 3 rings + a draped bead necklace chain

---

## What This Iteration Did NOT Touch

Saving these for iteration 4 based on the new reference photos founder shared:
- **Stained-glass arched windows** (current windows are plain amber rectangles)
- **Vintage gramophone** (new piece)
- **Stacked pink leather trunks with brass corners** (we have 1 trunk + a hatbox tower — could enhance the stack)
- **Dress form with ruffled gown** (new piece)
- **Painted botanical ceiling** (current ceiling is plain ivory)
- **Multiple gold curlicue wall sconces** (we have 2 sconces, plain)
- **Globe-shade lamps** vs. our cone lamps
- **Chaise / armchair detail upgrades** (still plain)
- **Fireplace** silhouette (still reads as flat panel against wall)
- **Bookshelf** silhouette (looks tilted/broken in screenshots)

---

## Acceptance Tests for Iter-3c

1. Buy all 7 vanity pieces in any order — they assemble into ONE cohesive vanity setup at `[-7, 0, 3]`.
2. The Hollywood mirror reads as a real bulb-lit dressing mirror (not just a gilded frame).
3. Bulbs visibly glow yellow when the mirror is built.
4. Stool is in front of the table, not floating elsewhere.
5. Perfume / brushes / hand mirror / jewellery are all clearly ON the table top, not on the floor.
6. Vanity Table reads as a real piece of furniture (drawer bank + kneehole + turned legs).

---

## Founder Reference Photos (logged for iter-4)

Founder shared 5 new screenshots from the Wicked movie showing the dorm room. Key elements that should drive iteration 4 decisions:

1. **3-panel bulb-lit dressing mirror** ✅ (shipped this iter)
2. **Stained-glass arched windows** with intricate leadlight pattern
3. **Painted botanical ceiling** (vines, flowers, foliage on cream)
4. **Gothic arch alcoves** in walls with wood paneling inside
5. **Quilted/tufted bedspread** with diamond pattern (better than our current duvet)
6. **Pink ruffled gown on dress form** (new piece)
7. **Stacked pink leather trunks** with brass corners and tassels
8. **Gold curlicue wall sconces** with globe shades
9. **Vintage gramophone** in background
10. **3-tier round curio table** with books and trinkets
11. **Pink mushroom-shade bedside lamp**
12. **Crystal multi-tier chandelier** ✅ (already have)

These are all candidates. Founder to direct which ones matter most for iter-4.
