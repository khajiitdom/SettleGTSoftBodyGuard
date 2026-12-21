# SettleGTSoftBodyGuard v2 — integrated implementation

## Architecture

Settle 2.0 is a standalone SKSE plugin. The official Faster HDT-SMP backend is its default and only required backend. It generates physics XML copies for seated/riding outfits and switches them through `DynamicHDT.SwapPhysicsFile`.

The project's custom FSMP extension remains optional and exists for GTSoftBody, Discontinuity Guard, and GPUSMP Owner API. It must not advertise the legacy Settle 1.x `MSG_WORLD_COLLISION_INTERFACE`; otherwise Settle 2.0 recognizes the fork and selects its legacy backend.

## Integrated implementation

The repository's v2 workflow performs the complete build in one run:

- Builds the custom FSMP extension from the pinned `Settle-hdtSMP64@030db06` base with the existing layout-safe GTSoftBody, Guard, and Owner API patch.
- Applies `patch/settle_v2_official_backend.patch` to suppress the legacy Settle 1.x interface advertisement.
- Builds upstream Settle 2.0.0 as a generic x64 `Settle.dll`, using its pinned CommonLibSSE-NG dependency.
- Packages a combined configuration and a Settle-only configuration for unmodified official FSMP.
- Validates the bridge export, Guard configuration, GPUSMP Owner API symbols, Settle INI, and absence of the legacy interface message from the custom FSMP source.

## Compatibility invariants

- Keep Discontinuity Guard configuration and behavior enabled by default.
- Keep Guard state outside `SkyrimSystem` and `SkyrimPhysicsWorld` so their layout does not drift.
- Preserve compile-time assertions for `sizeof(SkyrimSystem) == 192`, `sizeof(PhysicsItem) == 0x70`, `offsetof(PhysicsItem, m_physics) == 0x60`, and `sizeof(HeadPart) == 0xC8`.
- Preserve GTContactBridge ABI v1.1: C-compatible POD structures, bounded caller-owned buffers, target-generation checks, and allowlist-scoped collection.
- Preserve Plugin API 2.2.0 owner lifecycle and frame-event behavior.
- Keep the owner claim handle within the verified tail padding of `PhysicsItem`; do not grow its layout.
- Keep the Settle DLL independent of AVX2 compiler flags; only the custom FSMP extension is AVX2-specific.

## Settle 2.0 configuration

- `bAutoHug = 0` disables seated hug.
- `bRidingHug = 0` disables riding hug.
- These switches do not turn off all seat collision.
- FSMP Clothing Clipping Fix is used as-is.
- No Collision Only package or Settle + Clipping Fix package is shipped.

## Regression requirements

Build validation cannot prove game runtime behavior. The release must also be checked in Skyrim for long and short skirts while seated, 3BA/CBBE and UBE skin clearance, riding outfit changes, 3D reload, save loading while seated or mounted, discontinuity recovery, GT contact target-generation changes, and GPUSMP claim/release/relinquish lifecycle.

## Source revisions

- Settle 2.0.0: [Flob26/Settle commit 3fa22f3](https://github.com/Flob26/Settle/commit/3fa22f3c56bfd144002369059bae21676559dfca)
- Custom FSMP base: [Flob26/Settle-hdtSMP64 commit 030db06](https://github.com/Flob26/Settle-hdtSMP64/commit/030db060cc983734c62805e2106d279c2a82e45b)
- Guard reference: [YoucefNabil/FSMP-Discontinuity-Guard commit 2482933](https://github.com/YoucefNabil/FSMP-Discontinuity-Guard/commit/2482933c2aa0e15d679eb9ffbf1696d45992bf42)
