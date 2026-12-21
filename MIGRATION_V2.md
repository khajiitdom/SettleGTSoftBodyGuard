# Settle 2.0 migration

Status: **design / implementation work in progress**. This document is the acceptance contract for the v2 migration. It does not claim that the current main-branch artifact already implements this architecture.

## Decisions

1. **Settle 2.0 is a standalone SKSE plugin.** Use upstream `Flob26/Settle` at commit `3fa22f3c56bfd144002369059bae21676559dfca` (Settle 2.0.0) as the feature reference. Settle owns seat collision, seated hug, long-skirt leg colliders, hip/leg skin clearance, riding refresh, and save-load recovery.
2. **The default Settle backend is official Faster HDT-SMP.** The normal installation must not require this repository's modified `hdtSMP64.dll`. Settle 2.0 supplies one `Settle.dll` build for supported CPU configurations.
3. **The custom FSMP build is an optional extension, not a Settle dependency.** It exists only for this project's GTSoftBody contact producer and GPUSMP external mesh-owner API. It must not advertise the legacy Settle 1.x `WorldCollisionAPI` interface, otherwise Settle 2.0 detects it and selects its legacy fork backend.
4. **Keep FSMP Discontinuity Guard.** Use `YoucefNabil/FSMP-Discontinuity-Guard` at the inspected commit `2482933c2aa0e15d679eb9ffbf1696d45992bf42` as the Guard source reference. Preserve its config semantics and transition handling.
5. **Preserve binary layout contracts.** Guard state and settings must live outside layout-sensitive FSMP classes. Keep compile-time size/offset assertions for `SkyrimSystem`, `SkyrimPhysicsWorld`, and `ActorManager::PhysicsItem` / `HeadPart` where the consumer plugins depend on those layouts. Never trade Banner Physics or SMPFixes compatibility for a simpler member field.

## Why the current build is not v2 yet

The current main workflow clones `Flob26/Settle-hdtSMP64` at `b9364b80257786d2077598ee6eb81af9c8c4ff17`, a Settle 1.x FSMP fork, applies `patch/settle_bridge_guard_layoutsafe.patch`, and packages an artifact named `hdtSMP64-Settle-GTBridge-Guard-Owner-avx2-with-pdb`.

That is the legacy combined architecture. Settle 2.0's `main.cpp` still recognizes the 1.x `WorldCollisionAPI` interface when a fork build announces it. Therefore, simply installing the new Settle 2.0 source without removing that legacy interface from the custom FSMP build does **not** guarantee the official backend is selected.

## Target architecture

| Component | Responsibility | Distribution |
|---|---|---|
| Official Faster HDT-SMP | Normal SMP simulation and DynamicHDT Papyrus API | Required base |
| Settle 2.0 (`Settle.dll`) | Seat collision, leg hug, long-skirt collider, skin clearance, riding and save recovery | Standalone plugin |
| FSMP Discontinuity Guard | Teleport / pose-snap handling and fresh-system settling | Included in optional custom FSMP extension |
| GTSoftBody Contact Bridge ABI v1.1 | Bounded, generation-safe contact snapshots | Included in optional custom FSMP extension |
| GPUSMP Owner API | Explicit mesh claim/release and reload ownership | Included in optional custom FSMP extension |

The optional custom FSMP extension must remain usable with Settle 2.0's **official** backend. It must not send the legacy Settle world-collision SKSE message or retain the old seat-hug implementation as a hidden dependency.

## Migration work

### Phase 1 — Separate Settle from the FSMP build

- Remove the legacy `WorldCollisionAPI` publication and Settle 1.x engine-side seat/hug code from the custom FSMP extension target.
- Rename the extension artifact so it no longer claims to contain Settle.
- Document Settle 2.0 as a separately installed plugin.
- Do not ship a Collision Only variant or a Settle + Clothing Clipping Fix variant.

### Phase 2 — Rebase the FSMP extension

- Port GTContactBridge producer/core and the Plugin Owner API / PR #479 + #480 integration onto the Guard source.
- Retain the Guard algorithms and JSON settings from the selected FSMP Guard base.
- Move Guard state/settings out of layout-sensitive classes, rather than adding members to `SkyrimSystem` or `SkyrimPhysicsWorld`.
- Preserve `PhysicsItem` / `HeadPart` sizes and offsets; the owner handle must use verified tail padding only if the layout assertions prove it is safe.
- Keep ABI v1.1 generation checks, target allowlist ownership, bounded sample buffers, and C-compatible exports intact.

### Phase 3 — Compatibility and regression tests

The build is not releasable until all checks below pass:

- The custom FSMP extension builds against a pinned Guard source revision.
- The resulting FSMP does not publish the legacy Settle `WorldCollisionAPI`; Settle 2.0 logs its official-FSMP mode.
- The build retains the `GTFSMP_GetContactBridgeV1` export and plugin interface 2.2.0.
- `sizeof(SkyrimSystem)`, `sizeof(SkyrimPhysicsWorld)`, and the relevant `PhysicsItem` / `HeadPart` offsets match the documented compatibility contracts.
- GTContactBridge ABI, generation-mismatch, frame-timing, and owner lifecycle tests pass.
- Guard regressions pass for teleport, rotation discontinuity, pose snap, fresh-system settle, and save/load.
- In-game checks cover seated long skirts, seated short skirts, 3BA/CBBE and UBE skin clearance, horse mounting, outfit changes while mounted, 3D reload, and loading a save while seated or mounted.

## Settle 2.0 configuration and packaging

- `bAutoHug = 0` disables seated hug.
- `bRidingHug = 0` disables riding hug.
- These switches do not mean that all seat collision is disabled.
- FSMP Clothing Clipping Fix is installed normally; no Settle-specific compatibility package is required.
- The extension DLL/PDB remains an optional CPU-specific build. Settle's `Settle.dll` is independent of that AVX2 build and must not be renamed or bundled as an FSMP binary.

## Source pins inspected

- Settle 2.0.0: [Flob26/Settle commit 3fa22f3](https://github.com/Flob26/Settle/commit/3fa22f3c56bfd144002369059bae21676559dfca)
- FSMP Discontinuity Guard: [YoucefNabil commit 2482933](https://github.com/YoucefNabil/FSMP-Discontinuity-Guard/commit/2482933c2aa0e15d679eb9ffbf1696d45992bf42)
- Legacy base currently used by this repo: [Flob26/Settle-hdtSMP64 commit b9364b8](https://github.com/Flob26/Settle-hdtSMP64/commit/b9364b80257786d2077598ee6eb81af9c8c4ff17)
