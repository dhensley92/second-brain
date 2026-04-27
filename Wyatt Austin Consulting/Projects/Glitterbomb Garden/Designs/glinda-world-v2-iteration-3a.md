---
project: Glitterbomb Garden
title: Glinda World v2 — Iteration 3a (Procedural Texture Upgrade)
status: shipped
priority: high
parent-spec: glinda-world-v2.md
parent-iteration: glinda-world-v2-iteration-2.md
author: Founder (Dana) — captured by Wizard
created: 2026-04-26
shipped: 2026-04-26
commit: 45aa0a8
path-taken: A (direct patch by Wizard)
followup: glinda-world-v2-iteration-3b.md (GLB model imports — next session)
---

# Glinda World v2 — Iteration 3a (Procedural Textures)

After iteration 2 the founder reviewed the live build and the Wicked dorm reference photos (carved botanical wallpaper, herringbone parquet, marble fireplace, velvet upholstery, gilded chandeliers). She asked whether realism requires moving away from the standalone HTML file.

**Wizard's honest answer:** No, the HTML file model is fine — what's needed is (a) procedural canvas textures for surfaces, and (b) eventually external GLB models for hero pieces. We're splitting that into iteration 3a (textures, no external files) and iteration 3b (GLB imports).

This brief covers iteration 3a only.

---

## What Changed

### New: `_buildProcTextures()` Method

A single helper on the Game object that generates 6 procedural textures from canvas drawing, runs once on first interior-room build, results cached on `this._procTex`. No external HTTP, no asset files, no breaking change to the existing build.

| Texture | Pattern | Resolution | Tile Repeats | Used For |
|---------|---------|------------|--------------|----------|
| `parquet` | Herringbone walnut planks with wood grain striations + plank borders | 512×512 | 3×2.5 | Floor |
| `wallpaper` | Blush rose base + 6-petal damask florals at diamond grid + vertical silk stripes + accent dots | 256×256 | 6×3 | Walls (above wainscot) |
| `wainscot` | Deeper rose with vertical panel grooves + highlight | 256×64 | 8×1 | Lower wall paneling |
| `marble` | Cream base + 14 random vein strokes (variable width/opacity) | 256×256 | 1×1 | Fireplace surround, side table tops |
| `velvet` | Deep rose + 2400 noise specks + linear sheen gradient | 128×128 | 2×2 | Drapes, chaise |
| `plaster` | Ivory + sparse darker noise specks | 128×128 | 4×4 | Ceiling |

### Pieces Updated to Use Textures

| Piece | Before | After |
|-------|--------|-------|
| Floor | Flat 0xC8A05A + 19 darker stripe meshes for "herringbone" | Walnut parquet texture (true herringbone pattern), single mesh; stripe meshes removed |
| Walls (4 walls) | Flat 0xF2D4CC | Damask wallpaper texture |
| Wainscot (lower wall band) | Flat 0xE8C4BA | Vertical-panel wainscot texture |
| Ceiling | Flat 0xFFF8F5 | Subtle plaster texture |
| Velvet Drapes (L+R) | Flat 0xC4407A | Velvet texture |
| Chaise Lounge | Flat 0xC04070 + matte gold legs | Velvet texture upholstery + polished gold legs (metalness 0.6 → 0.85) |
| Fireplace Surround | Flat 0xFFFAF5 | Marble texture + polished gold inlays |
| Side Tables ×2 | Flat 0xF5F0EC | Marble tops + polished rose-gold pedestals |

### Subtle Floor Gloss Layer

A second flat plane just above the floor with low-opacity white + high metalness gives a polished-parquet shine without expensive reflections.

---

## Why This Approach

The floor + walls + ceiling are ~70% of pixels in any screenshot. Texturing them alone is the single biggest perceived-quality jump short of importing real 3D models. Procedural canvas textures cost almost nothing on iPad Safari (generated once, cached, no network), and they sidestep the need for any asset pipeline / build step / external hosting.

This sets up iter-3b cleanly: when we add GLTFLoader and external GLB models for hero pieces, the procedural textures stay as the room shell.

---

## Three.js r128 Compatibility Notes

- `CanvasTexture` ✓ available in r128
- `RepeatWrapping` ✓ available
- `texture.anisotropy` ✓ available
- All material properties used (`map`, `roughness`, `metalness`, `transparent`, `opacity`) ✓ work in r128
- No external module imports needed
- No upgrade to Three.js version required

---

## Performance Impact

- Memory: ~6 canvas textures × ~512×512 RGBA = ~6MB GPU memory. Well under iPad budget.
- CPU: textures built once on first world entry (~50–100ms one-time cost). Subsequent world entries use cache.
- Frame rate: no per-frame impact. Texture sampling is GPU-side.

---

## Acceptance Tests

1. Cold-load Glinda's Bubble Palace → walls show damask floral pattern, not flat blush
2. Floor reads as walnut herringbone parquet, not yellow stripes
3. Buy fireplace → surround shows marble veining, not flat white
4. Buy chaise → upholstery shows velvet pile texture
5. Buy drapes → fabric shows velvet sheen
6. Other 3 worlds (elphaba/shiz/emerald_city) unaffected — only `interior: true` worlds use procedural textures
7. No console errors on iPad Safari
8. Save/load still works (no schema changes)

---

## What's Next — Iteration 3b (Future Session)

External GLB model imports for hero pieces. Outline:

1. Add `<script>` tag for `THREE.GLTFLoader` (r128 examples)
2. Curate 8–10 free CC0 models from:
   - **Quaternius** — Ultimate Furniture Pack, Ultimate Decoration Pack
   - **Kenney.nl** — Furniture Kit
3. Place GLB files in `games/wicked-tycoon/assets/models/`
4. Replace primitive geometry for: vanity, wardrobe, bed (frame + headboard), gramophone, ornate clock, large mirror frame, picture frames
5. Keep procedural pieces for: small items (slippers, diary, bouquet, tea set, bird cage)

Estimated work: ~2 hours. Best as a Morrible-led pipeline task (Elphaba curates, Fiyero implements, Boq tests, Glinda ships).

---

## Out of Scope for 3a

- Bed silhouette rebuild (deferred to 3b — would benefit from a real GLB bed model)
- Bloom post-processing / env maps (would require swapping `renderer.render` for `composer.render` — moderate surgery, low ROI vs. 3b)
- Other worlds
