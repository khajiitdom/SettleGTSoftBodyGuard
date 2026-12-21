# Changelog

## 2.0.0 — Settle 2.0 backend integration

### Added
- Standalone Settle 2.0 `Settle.dll` built independently of the AVX2 FSMP extension.
- Official Faster HDT-SMP backend using generated physics XML copies and DynamicHDT physics-file swaps.
- Seated long-skirt leg collider, hip/leg skin clearance, and improved seated body-collider margin from upstream Settle 2.0.
- Riding outfit refresh and save-load physics recovery from upstream Settle 2.0.
- Separate official-FSMP-only and combined GTSoftBody/Guard/GPUSMP build artifacts.

### Changed
- Custom FSMP extension no longer publishes the legacy Settle 1.x `MSG_WORLD_COLLISION_INTERFACE`.
- Settle 2.0 therefore selects its official-FSMP backend even when the optional GTSoftBody/GPUSMP FSMP extension is installed.
- Discontinuity Guard and GTSoftBody/GPUSMP extension remain in the custom FSMP build.
- Settle plugin packaging is independent of the AVX2 extension.

### Removed
- Settle 1.x world-collision interface advertisement from the custom FSMP plugin interface.
- Collision Only installation variant.
- Settle-specific Clothing Clipping Fix compatibility package.

### Compatibility
- Official Faster HDT-SMP for the standalone Settle 2.0 artifact.
- FSMP Clothing Clipping Fix as-is.
- Optional custom FSMP extension for GTSoftBody Bridge, Discontinuity Guard, and GPUSMP Owner API.
- GPUSMPPhysicsNG installed separately.

### Verification notes
- Build and binary checks are performed by `.github/workflows/build-v2.yml`.
- Skyrim runtime behavior must still be confirmed in-game; successful compilation alone does not prove seated cloth, riding, or save-load behavior.
