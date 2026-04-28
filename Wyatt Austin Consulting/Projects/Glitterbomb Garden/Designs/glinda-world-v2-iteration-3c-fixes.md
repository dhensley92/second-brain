---
project: Glitterbomb Garden
title: Glinda World v2 — Iteration 3c-fixes (Stool / Brushes / Jewellery / Mantle)
status: shipped
priority: medium
parent-spec: glinda-world-v2.md
parent-iteration: glinda-world-v2-iteration-3c.md
author: Founder (Dana) — captured by Wizard
created: 2026-04-27
shipped: 2026-04-27
commit: c39d7ef
path-taken: A (direct patch by Wizard)
---

# Glinda World v2 — Iteration 3c-fixes

Quick follow-up patch to iter-3c (Hollywood vanity mirror, commit `a07964a`). Founder reported the vanity area still didn't compose right and Mantle Décor was floating mid-air next to the fireplace.

## Issues Patched

| Bug | Before | After |
|-----|--------|-------|
| **Vanity Stool** | Pad-offset put the stool at world `[-7,0,3]` — *inside* the vanity table | Offset corrected to `(-0.5, 0, 3.7)` so stool spawns at `[-7,0,4.2]`, in front of the table where you sit |
| **Vanity Brushes** | Brush cup nudged left to clear jewellery, but handle/bristle loop still computed positions around `(0,?,0)` so they floated where the cup used to be | Hoisted cup xz to `cx, cz` constants and added them inside the loop. Brushes now stay in their cup. |
| **Vanity Jewellery Stand** | Internal `(0,?,0)` placement overlapped Brushes at vanity center | `sub.position.x += 0.55` shifts jewellery to the right side of the vanity |
| **Mantle Décor** | No sub-group; geometry built at floor level next to fireplace | Wrapped in sub-group at offset `(-2, 2.62, 0)` so all decor sits ON the fireplace mantle. Also rebuilt to 3-piece candlesticks + porcelain urn with gold trim + small framed photo (was thin sticks + plain vase) |

## Commit

[`c39d7ef`](https://github.com/dhensley92/glitterbomb-garden/commit/c39d7ef) — `fix: vanity placements + mantle decor anchored on fireplace`

41 insertions, 20 deletions, 1 file. Live on Cloudflare ~60s after push.

## Lineage

- iter-3b (`a2ec7cf`): bed assembly + tabletop pedestals + wardrobe rebuild
- iter-3c (`a07964a`): Hollywood vanity mirror with bulb halo
- **iter-3c-fixes (`c39d7ef`): stool / brushes / jewellery / mantle décor placement** ← this doc
- iter-3d (planned): cinematic overhaul — see `glinda-world-v2-iteration-3d-cinematic.md`
