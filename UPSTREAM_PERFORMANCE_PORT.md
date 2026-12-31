# Upstream performance port: Android

Target base: `upstream/pc-draw-batching-skinning` (Android ARM64 / Bionic / FEX / Vulkan source mirror).
Working branch: `integration/upstream-performance-2026-12-31`.

## Applied in this branch

### Above-60-FPS physics correction

Ported the implementation of upstream PC commit `462d5c5489987d1a6e678d042226653afb016672`
into `tools/probe_tlou.py`.

- Enabled by default when normal fixes are enabled.
- Set `TLOU_ABOVE_60_FIXES=0` to disable it.
- Set `TLOU_FIXES=none` to disable the general patch set (including this fix).
- The existing `image_patches()` routine validates every original byte in a patch group against
  the prepared executable before applying that group. If any expected byte differs, the complete
  above-60 patch group is omitted. This is not a substitute for testing the exact installed game
  update and FEX behaviour on-device.

The patch corrects frame-time assumptions affecting pushed objects, slow physics bodies, Joel's
turning while aiming/holding objects, and water-ripple timing. The upstream author documented
fixed-time-step measurements; visual/gameplay validation on this Android build is still required.

## Upstream native renderer work inspected, not yet ported

### Draw-state batching — upstream commit `484fe5a0da2e00f814091ae64af0a35da36316fe`

The PC change is a coordinated renderer change, not a single setting. It includes:

- Reuse of render targets, render state and dynamic state when consecutive draws remain in the
  same render pass and the relevant state is unchanged (`GOW3_REPEAT_STATE`).
- Vulkan descriptor update templates for eligible push-descriptor layouts
  (`GOW3_PUSH_TEMPLATES`).
- A 4 KiB page table for tracking read ranges (`GOW3_READ_PAGES`).
- Related changes to rasterizer submission, descriptor binding, scheduler timing and release
  grouping.

PC benchmark reported 68.6 → 71.7 FPS at 720p on a GTX 1050 Ti in the university scene. This is
not an Android result and must not be represented as one.

### Native GPU skinning — upstream commits
- `8d6605aff0c2a9a00fe63afeba3d6cbe860318ff`
- `e4e7de33d85c518a47b09093e49ef171f207cc15`

The PC implementation intercepts selected game compute dispatches, batches mesh metadata, and
runs a host compute shader. It depends on coordinated changes to Liverpool command handling,
rasterizer scheduling, buffer-cache lifetime/epoch tracking, synchronization, and shader build
integration. It also requires buffer device addresses and shader int64 support. The Android source
does not contain `gow3_skinning.cpp` at the expected renderer path, so copying only the two
skinning files would not compile or be correct.

The PC author reported 43.5 → 52.4 FPS at 720p in one GTX 1050 Ti university-scene test. This is
not an Android benchmark.

## Porting rules / next validation

1. Compare the Android renderer's exact base files with the parents of the upstream PC commits
   before applying multi-file renderer diffs. Do not overwrite Android-specific synchronization,
   presentation or memory paths with PC versions.
2. Port draw-state batching as a coherent set, then compile the ARM64 Vulkan library with the
   repository's Android NDK workflow.
3. Port GPU skinning only after confirming the target Vulkan driver's buffer-device-address and
   shader-int64 support and preserving the original dispatch as a fallback for unknown shapes.
4. Run the Android unit/runtime contract tests, build and inspect the APK, then validate gameplay
   on-device. A successful compile is not proof of visual correctness or a frame-rate gain.
