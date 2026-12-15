# Performance Report — Abyss Garden (remix)

**Date:** 2026-12-14
**Gate:** GPU frame time ≤ 11 ms avg, no frame > 16.7 ms during a scripted 60 s fly-through
**Target spec:** Windows 11 25H2 · Chrome 157 · RTX 5070 Ti · Ryzen 7800X3D · 180 Hz · 2560×1440

## Method

- **GPU timestamp queries** — query 0 written at main-pass begin, query 1 at composite end →
  full GPU frame time per frame (`timestamp-query` confirmed available on the test adapter).
- **CPU frame-time log** — true render-to-render interval recorded every frame of the scripted
  fly-through (`FLY_PATH`, 16 keyframes, 60.0 s), ring buffer 16 384 samples.
- **Backpressure** — at most one frame of GPU work in flight (`gpuBusy` gate); no queue buildup.
- The page generates the report itself at fly-through completion (HUD + console +
  `window.__abyss.getPerfReport()`); this document reproduces that output.

## Environment of this run (IMPORTANT CAVEAT)

This sandbox renders through **headless Chromium 158 + SwiftShader (CPU software rasterizer)**,
not the RTX 5070 Ti target. Absolute numbers below are **2–3 orders of magnitude away from the
target and must not be read as target-hardware measurements**. They establish that the
measurement pipeline (timestamp queries + frame log + auto report) works end-to-end and document
pacing behavior on this environment.

## Results — 2560×1440, 4× MSAA, scripted 60 s fly-through

| Metric (ms)        | CPU frame time | GPU frame time (timestamp) |
|--------------------|---------------:|---------------------------:|
| samples            | 59             | 60                         |
| **avg**            | **2889.1**     | **2871.5**                 |
| **p99**            | **4733.1**     | **4724.0**                 |
| **max**            | **4733.1**     | **4724.0**                 |
| min                | 1499.9         | 1486.6                     |

*Footnote:* with n = 60, the p99 order statistic coincides with the max.

Raw machine-readable report: produced verbatim by `window.__abyss.getPerfReport()` at the end of
the fly-through (also captured during this run).

## Pacing analysis

- CPU avg ≈ GPU avg (2889.1 vs 2871.5 ms): CPU never queues ahead of the GPU — backpressure
  keeps exactly one frame in flight, so frame intervals track GPU time 1:1.
- No unbounded queue growth is possible by construction; observed intervals equal per-frame GPU
  cost even at the 4.7 s worst case (dense-kelp canyon section under software rasterization).

## Supporting data points (SwiftShader)

- Scene without MSAA at 1280×720: **60.1 fps** (16.7 ms avg, 601 frames / 10 s).
- 4× MSAA at 1280×720: 1120 ms avg GPU (≈66×) — SwiftShader's software MSAA path is
  pathological; hardware GPUs resolve MSAA in ROP/tile memory at a typical 1.5–3× fragment cost,
  so this multiplier does not extrapolate to the target.

## How to reproduce on the target machine

1. Serve/open `index.html` in Chrome 157 on the target machine at 2560×1440.
2. Start the scripted fly-through: URL `?flythrough=1` (or press **KeyF**).
3. Wait 60 s — the report (CPU + GPU avg/p99/max/min) appears in the HUD and console, and is
   available via `window.__abyss.getPerfReport()`.

## Verdict

- **Gate B cannot be executed against real target hardware from this sandbox.** The harness,
  logging, timestamp queries, and report generation are in place and verified working; the
  numbers above are the honest SwiftShader measurements for this run and are not representative
  of the RTX 5070 Ti target.
