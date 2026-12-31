# Android upstream performance port

## Native GPU skinning

The core of upstream commit `8d6605aff0c2a9a00fe63afeba3d6cbe860318ff` and its host shader are integrated into the Android ARM64/Bionic renderer. The compute queue intercepts recognized mesh-skinning dispatches, batches them for the Vulkan recording thread, and retains the game's original shader for unknown or unsupported dispatches. `GOW3_SKINNING=0` disables the optimization; `GOW3_SKINNING=verify` keeps the original game dispatch active for comparison.

The Android `RELEASE_MEM` handler is reused for each batched release so existing readback, deferred-fence and backing-memory rules remain in place. The PC-only coalesced fence-recording implementation and the follow-up `KnownMesh` / `ObtainUnchanging` cache optimization from `e4e7de33d85c518a47b09093e49ef171f207cc15` are not included in this initial port.

The skinning path is created only when Vulkan buffer-device-address and shader-int64 requirements are met; otherwise the normal game dispatch path remains active. A zero-safe buffer-device-address accessor adapts the upstream implementation to Android's Buffer interface.

**Validation status:** source integration only. No ARM64 APK build, shader compile, device-side verify run or Android FPS measurement has been completed. PC benchmark figures are not Android measurements.
