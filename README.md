# FurrVI POTATO

POTATO is [larp](https://github.com/gamingwithhomie/larp), a VIctory fork, tuned for **RTX 30-series** cards with ray
tracing kept on. The FurrVI launcher's **POTATO** card (launcher 1.0.51 and later) downloads the latest release from
this repository and starts it.

It is built from FurrVI ASTRA's tree ([furrVI-astra](https://github.com/furrVIco/furrVI-astra)) merged with upstream
larp's newer main, plus open upstream PRs that cut GPU and CPU work a frame or soften hitches.

## What a release holds

- `furrVI-potato-<version>.zip`: what the launcher downloads.
  - `bin\larp.exe`
  - `bin\D3D12\D3D12Core.dll`: DirectX 12 Agility SDK 1.620.2. larp gets no D3D12 device without it.
  - `bin\streamline\`: NVIDIA Streamline / DLSS runtime.
  - `bin\fsr\`: AMD FidelityFX runtime (FidelityFX SDK v2.4.0 signed DLLs): FSR upscaling and FSR frame generation,
    the frame generator RTX 30 cards can use.
  - `shader-replace\`: the replacement shaders larp's build compiles.
- `furrVI-potato-<version>-source.zip`: the complete source `larp.exe` was built from (GPL-3.0), with
  `furrvi-potato.patch`.

No game files are included: larp runs your own copy of the game.

## What's in v1.1.2

v1.1.1 plus five more open upstream PRs for the CPU cost of each frame (not yet reviewed upstream: a test build):
#1755 (descriptor staging ranges checked without a lock), #1762 (resource lookups without a lock), #1765 (object
bookkeeping without a lock on the common paths), #1766 (stall counters padded apart) and #1752 (the write watch asked
without a reset, opt-in: `LARP_WATCH_NO_RESET=1`). The shader translator, replacement shaders and pipeline
descriptions are unchanged, so updating keeps the shader and pipeline caches.

## What was in v1.1.1

v1.1.0 plus:

- A fix for a GPU hang: #1448's later fix from its author (`006c60a`), so an object the game lets go of is never
  freed while a submission being registered still uses it.
- Two more open upstream PRs, both approved upstream: #1526 (lock-free region checks on the draw, copy and read
  paths) and #1537 (lock-free buffer-object lookups on the copy, write and release paths).

The shader translator and pipeline descriptions are unchanged from v1.1.0, so updating keeps the shader cache.

## What was in v1.1.0

Upstream larp main `7811930` (2026-12-07: 139 commits newer than v1.0.0's base, with #1041, #1070, #1090, #1092 and
#1096 now merged upstream), everything below from v1.0.0, and five more open upstream PRs:

- #1444: ray-tracing structure builds cost less CPU and GPU time (the bottom-level table stays on the card, barriers
  are coalesced, fewer lock round-trips).
- #1485: redundant GPU-wide barriers are dropped or folded together.
- #1448: a faster present path, without a redundant back-buffer barrier.
- #1557: repeated fixed-function state calls are skipped.
- #1230: empty command lists are not submitted.

`furrvi-potato.patch` is now the full difference from upstream `7811930`.

## What was in v1.0.0

Upstream larp main `1c44a1e` (2026-12-06) plus:

- FurrVI ASTRA v1.1.3's changes (`LARP_RT`, `LARP_PRECOMPILE=1`, the mod menu loader, pipelines written at exit,
  and the upstream PRs ASTRA carries).
- Open upstream PRs:
  - #995, #1043: ray queries skip procedural geometry; the debug ray-tracing counters are off.
  - #966: NVIDIA's driver shader cache is filled once per driver, so fewer first-use stalls.
  - #905: stale descriptor slots release their textures (less VRAM creep in long sessions).
  - #1025, #1014, #868, #1065, #1041, #1066, #1067, #1070, #1073, #936, #1096: CPU hot-path cuts (fewer state
    changes, copies, small uploads and allocations a frame).
  - #1092: faster shader translation, same output.
  - #1074, #1075: opt-in hitch softeners (the launcher turns them on for POTATO).
  - #1090: fixes the dark tile mosaic on water near lights on NVIDIA.

`furrvi-potato.patch` is the full difference from upstream `1c44a1e`.

## Settings the launcher sets

`LARP_RESOLUTION` (1920x1080), `LARP_UPSCALER=dlss`, `LARP_UPSCALER_SCALE` (0.5, DLSS Performance),
`LARP_FRAME_RATE` (60), frame generation off, `LARP_REFLEX=on`, `LARP_RT` (1, on), `LARP_TEXTURE_DETAIL`
(1 level down), and the frame-time spike limit (`LARP_PIPELINE_WAIT_MS=8`, `LARP_PIPELINE_WAIT_MULTI_DROP=1`,
`LARP_QUAD_NO_WAIT=1`). On its first start the launcher also lowers some of larp's graphics settings that are
still at their defaults (BVH, shadows and lighting medium; reflections, volumetrics, water and hair low). All of
these are in the POTATO card's Options, and they win over larp's F10 menu.

Frame generation needs about 40 real fps to look clean. Below that, leave it off; above it, use FSR.

## Licence

larp is GPL-3.0 (`LICENSE`). The Agility SDK, NVIDIA and AMD files are redistributed under their own licences, which
are included in the release zip.
