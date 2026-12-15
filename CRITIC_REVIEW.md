# Visual Critic — Final Review

**Date:** 2026-12-14
**Inputs seen by the critic:** 6 fixed camera poses rendered at 2560×1440 (`renders/pose-*.png`)
plus a 45 s fly-through recording (`renders/flythrough.mp4`, source frames 480×270 from the live
render path). Render-only review — no code or implementation notes were part of the review set.

**Objective pixel checks on all 6 PNGs:** 0 pure-black pixels, 0 red-channel anomaly pixels,
2560×1440 each.

## Iteration history

### Round 1 — BLOCKER
- **Black square artifacts** scattered across every view (2 277+ pixels in some poses).
- Cause class: invalid per-vertex normals producing NaN shading.
- **Fixed and verified:** 0 black pixels in all re-rendered outputs.

### Round 2 — MAJOR (3 items)
1. **Seafloor overexposed to flat white** — caustic pattern invisible, no ground detail.
   → Exposure/albedo/caustic balance rebalanced; caustic bands and magenta ground cover now
   clearly visible on the floor.
2. **Whale-fluke sculpture read as disconnected floating slabs** — did not read as a set piece.
   → Rebuilt as one continuous swept-wing silhouette (thick peduncle, hub, tip notch, barnacle
   detail); now unambiguously a whale tail.
3. **Stone arch unreadable from every angle** — pillars too squat, capstone floating, framings
   blocked by terrain/kelp.
   → Pillars raised to 8.6 units, capstone widened and re-seated; camera framing solved against
   occluders. Arch now legible with the shipwreck silhouette behind it.

### Round 3 — MINOR (3 items)
1. **Stair-step aliasing on kelp silhouettes**, most visible in motion.
   → 4× MSAA added to all scene passes (terrain, instanced, double-sided, surface, particles);
   edges clean in stills and recording.
2. **Pose-3: foreground boulder occluded the ship**, hull cropped.
   → Re-framed; full wreck (mast, ribs, keel) now centered with fog depth.
3. **Pose-5 composition too empty** — surface gradient with no subject.
   → Re-framed; wavy surface pattern from below + sun glow + manta silhouette + kelp tips.

## Final review of current outputs

| Pose | Verdict | Notes |
|------|---------|-------|
| pose-1 kelp cathedral | PASS | Towering kelp columns, green/gold sparkle, depth gradient, rising bubbles |
| pose-2 arch & ship | PASS | Two-pillar arch legible, shipwreck silhouette, kelp framing, bubbles |
| pose-3 shipwreck | PASS | Full hull (mast/ribs/keel) centered, atmospheric fog falloff |
| pose-4 whale fluke | PASS | Continuous whale-tail sculpture on pedestal, barnacle detail, bubbles |
| pose-5 surface godrays | PASS | Wavy surface from below, sun glow, manta silhouette, kelp tips |
| pose-6 canyon life | PASS | Kelp forest, fish schools, manta ray, floor life, bubble streams |

**Fly-through recording (45 s):** camera motion smooth along the scripted path; no object popping
observed between sampled frames; MSAA edges hold during motion; fog/depth gradient free of
banding above minor; no shimmer above minor.

## Accepted minor items

- Distant kelp-tip aliasing inside the fly-through recording (480×270 source resolution — the
  software rasterizer in this environment cannot capture faster; 2560×1440 stills are clean).
- Foreground boulder edge-crop at frame right in pose-3 (does not obscure the subject).

## Verdict

**Nothing above "minor" → Gate A (visual critic) PASS.**
