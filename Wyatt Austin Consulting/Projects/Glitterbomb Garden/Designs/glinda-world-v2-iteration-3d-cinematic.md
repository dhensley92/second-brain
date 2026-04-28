---
project: Glitterbomb Garden
title: Glinda World v2 — Iteration 3d (Cinematic Overhaul)
status: shipped
priority: high
parent-spec: glinda-world-v2.md
parent-iteration: glinda-world-v2-iteration-3c-fixes.md
author: Founder (Dana) — captured by Wizard
created: 2026-04-28
shipped: 2026-04-28
commit: fe6945c
path-taken: A (direct patch by Wizard)
target-aesthetic: AI-generated reference image of pink Glinda dorm room with cinematic lighting, gold accents, neon signs, layered lounge
---

# Glinda World v2 — Iteration 3d (Cinematic Overhaul)

Founder shared a reference screenshot (4-panel collage of an over-the-top pink Glinda dorm with cinematic lighting, gold accents, neon signs, and layered seating) plus a comprehensive guide on how to push our Three.js scene from "stylized cartoon" to "cinematic fantasy." This iteration follows that guide directly.

## Founder's 5-Lever Framework

| Lever | Weight | Implementation in iter-3d |
|-------|--------|---------------------------|
| 1. Cinematic Lighting | 50% of look | Soft pink ambient + warm gold directional with shadows + multiple per-object point lights |
| 2. Materials | 40% of look | High metalness gold (0.9) + low roughness reflective floor (0.05) + emissive neon signs |
| 3. Architecture | varies | Reference wants 2x ceiling + arched windows + balcony — partially in scope this iter |
| 4. Layering / Clutter | varies | Already partly addressed in iter-3a–3c; continuing |
| 5. WOW Elements | sells it | Sparkle particles + neon emissive "G" sign + animated chandelier flicker |

## Honest Reality Check

The reference image is essentially Unreal Engine / cinematic AI render quality. We're constrained to:
- Three.js r128 (loaded from CDN)
- Single HTML file deployment (Cloudflare Pages)
- iPad Safari performance (no aggressive draw call counts)
- Procedural geometry only (no GLB model loads in this iter)

We can get **dramatically closer** than current state by leveraging:
- Lighting (effectively free perceptual upgrade)
- Materials (free with existing geometry)
- Particles (cheap, big visual impact)
- Bloom post-processing (one external script, big impact)

We **cannot** match the reference exactly without external 3D models and a full architecture rebuild. That's iter-4+ if founder wants to go further.

## Scope

### IN SCOPE — iter-3d

1. **Lighting overhaul**
   - Soft pink AmbientLight (was warm cream — change to `0xFFE0F0` at 0.55 intensity)
   - Warm gold DirectionalLight with `castShadow = true`, 2048×2048 shadow map, repositioned for dramatic angle
   - Reduce per-object dimming from previous iters; let lighting do the work
   - Verify chandelier still pulses and reads as the light source

2. **Material upgrades**
   - All gold accents (chandelier, sconces, fireplace inlay, mirror frame, doorknobs, urn rim, etc.) → `metalness: 0.9, roughness: 0.18, emissive: 0x332200` (subtle internal warmth)
   - Floor parquet → keep texture, but reduce roughness to 0.18 for slight reflection (was 0.45)
   - All "neon" or sign elements → emissive material with `emissiveIntensity: 1.5+`
   - Window panes → emissive bright white to simulate bright outside light

3. **Sparkle particle system**
   - 350 floating pink/white/gold sparkle dots throughout the room interior
   - Slow Y rotation + subtle vertical drift on Math.sin
   - Additive blending so they read as "magic dust"
   - z-index: behind UI, in front of furniture
   - iPad-safe: capped at 350 with cheap PointsMaterial

4. **Neon "G" sign**
   - Glowing pink neon "G" on one wall, emissive
   - New buyable piece OR fixed-as-room-shell
   - Reference: panel 4 of founder's collage shows "It's Good To See Me Isn't It?" neon

5. **Bloom post-processing** (if achievable in r128 single-file setup)
   - Add `EffectComposer` + `RenderPass` + `UnrealBloomPass` from r128 examples via additional CDN script tag
   - Threshold ~0.7, strength 0.6, radius 0.9 — soft bloom only on emissives
   - Fall back gracefully if bloom can't load (still render normally)

### OUT OF SCOPE — iter-3d

- Triple ceiling height (would break current layouts and player bounds)
- Curved walls (full architecture rebuild)
- Second-level balcony with staircase (major new geometry + collision)
- GLB model imports (different project tier, see iter-4 plan if pursued)
- Touching other 3 worlds (Elphaba/Shiz/Emerald City) — Glinda only

These are documented as iter-4 candidates if founder wants to push further after seeing iter-3d.

## Acceptance Tests for Iter-3d

1. Cold-load Glinda's Bubble Palace. Lighting should feel **warm pink/gold cinematic**, not flat cream.
2. Floor should subtly reflect bright objects (chandelier, windows).
3. Gold accents (chandelier ring, mirror frame, mantle inlay) should look noticeably more metallic and luxurious.
4. Sparkle particles visible drifting in the air, especially in the upper half of the room.
5. At least one neon emissive sign visible on a wall (the "G").
6. If bloom loaded: bright objects (chandelier candles, window panes, neon sign) get a soft glow halo.
7. Frame rate ≥30fps on iPad with all 52 pieces built.
8. No save schema changes — old saves still work.

## Reference Material

- Founder's 4-panel reference collage (cinematic Glinda dorm)
- Founder's master prompt + supporting code snippets:
  - Lighting setup (pink ambient + gold directional + shadows)
  - Gold material template (metalness 0.9, roughness 0.2, subtle emissive)
  - Reflective floor (roughness 0.05)
  - 500-particle sparkle system
  - Gilded gothic window via THREE.Shape

## Lineage

- iter-3b (`a2ec7cf`): bed + pedestals + wardrobe
- iter-3c (`a07964a`): Hollywood vanity mirror
- iter-3c-fixes (`c39d7ef`): stool/brushes/jewellery/mantle placements
- **iter-3d (in progress)**: cinematic overhaul ← this doc
- iter-4 (proposed if founder wants more): triple ceiling, arched windows, second level, GLB models

## Update Log

### Shipped 2026-04-28 — commit `fe6945c`

**Lever 1 — Cinematic Lighting (50% of look) — DONE**
- Ambient: warm cream 0xFFEFE0/0.62 → soft pink 0xFFE0F0/0.55
- Replaced fill DirectionalLight with: warm gold key (0xFFF5D7, 1.05) + cool pink rim (0xFFB8D4, 0.35)
- `castShadow = true` + 2048×2048 shadow map + tuned camera bounds
- Renderer shadow map enabled with PCFSoftShadowMap
- Window PointLights bumped to 0.85 intensity, range 16
- Room glow shifted to pink (0xFFC8DC, 0.42)
- Three new per-zone accent PointLights: bed (pink), vanity (gold), fireplace (amber)

**Lever 2 — Materials (40% of look) — DONE**
- Floor parquet: roughness 0.55 → 0.22, metalness 0.05 → 0.18, envMapIntensity 1.0
- Window panes: emissive intensity 0.55 → 1.6, color 0xFFE8C8 (bloom-friendly)

**Lever 5 — WOW Elements (sells it) — DONE**
- 350-particle sparkle system across upper interior (PointsMaterial, additive blending)
- Sparkle drift hook in update loop (Y-rotation + sin vertical wobble)
- Neon "G" sign on back wall between windows (emissive torus + crossbar + dark backing)
- Pink wash PointLight from neon onto wall, with sin flicker + random dropout

**NOT in iter-3d (deferred to iter-4 if pursued)**
- Bloom post-processing — judged not worth it: r128 examples need extra script tag, and the bright emissives + sparkles deliver most of the "magic glow" without it
- Triple ceiling height — would break layouts + player bounds
- Curved walls — full architecture rebuild
- Second-level balcony/staircase
- GLB model imports

### Acceptance Verification (pending playtest)

Founder to verify:
1. Walls pink-blush, not white or brown
2. Floor subtly reflects bright objects
3. Gold accents look more metallic
4. Sparkle particles visible drifting in upper room
5. Neon "G" visible on back wall, flickering
6. Bed area, vanity, fireplace each get visible accent lighting
7. Frame rate ≥30fps on iPad with 52/52 built

If acceptance passes → next iteration is founder's choice between:
- iter-4a: more new pieces (gramophone, trunk stack, dress form mannequin)
- iter-4b: architectural drama (taller ceiling, arched windows, balcony)
- iter-4c: GLB asset pipeline (real 3D models for hero pieces)

