# SettleGTSoftBodyGuard v2

Settle 2.0 seat and riding behavior, with the project's GTSoftBody contact bridge, FSMP Discontinuity Guard, and GPUSMP mesh-owner integration.

## v2 architecture

- **Settle 2.0** is a standalone SKSE plugin built as `Settle.dll`. It uses the official Faster HDT-SMP backend through `DynamicHDT.SwapPhysicsFile`.
- **The custom FSMP extension** is retained only for GTSoftBody contacts, Discontinuity Guard, and GPUSMP mesh ownership. The build no longer advertises the legacy Settle 1.x `WorldCollisionAPI`, so Settle 2.0 selects its official-FSMP backend.
- **Settle.dll is generic x64**, not AVX2-specific. The custom FSMP extension remains AVX2-specific and is optional when only Settle 2.0 is needed.
- **Discontinuity Guard and layout compatibility remain enabled.** Guard state is stored outside layout-sensitive FSMP objects. Compile-time assertions protect `SkyrimSystem`, `PhysicsItem`, and `HeadPart` contracts.
- **FSMP Clothing Clipping Fix works as-is.** There is no Collision Only package and no Settle + Clipping Fix compatibility package.

## Build artifacts

The `Build SettleGTSoftBodyGuard v2` workflow builds both outputs from pinned upstream revisions.

| Artifact | Contents | Use |
|---|---|---|
| `SettleGTSoftBodyGuard-v2-Combined-AVX2` | `Settle.dll`, Settle data/INI, custom `hdtSMP64.dll` + matching PDB | Full GTSoftBody + Guard + GPUSMP configuration |
| `Settle-2.0-Official-FSMP` | `Settle.dll` and Settle data/INI only | Settle 2.0 with an unmodified official FSMP installation |

Install GPUSMPPhysicsNG separately when using its mesh-owner integration. Keep the custom FSMP DLL and its matching PDB together. The Settle plugin and its data files are independent of the AVX2 extension.

## Settle 2.0 behavior

The upstream Settle 2.0 implementation supplies:

- Seat collision and seated cloth hug.
- Long-skirt thigh/shin collider while seated.
- Skin-aware hip/leg clearance and increased body-collider margin.
- Riding refresh after outfit changes and 3D reloads.
- Physics swap recovery after loading a save while seated or mounted.
- One generic `Settle.dll` build for supported x64 CPUs.

`bAutoHug = 0` disables seated hug; `bRidingHug = 0` disables riding hug. These settings do not disable all seat collision.

## Custom FSMP extension

The extension keeps:

- GTSoftBody Contact Bridge ABI v1.1, generation-safe target ownership, bounded snapshots and contact collection.
- FSMP Discontinuity Guard for teleport, pose snap, and fresh-system settling.
- Plugin API 2.2.0 mesh-owner and frame-event interface for GPUSMPPhysicsNG.
- Layout-safe external mesh ownership and compile-time layout assertions.

Settle 2.0's legacy fork interface message is explicitly suppressed in the custom FSMP build. This prevents the standalone plugin from choosing the Settle 1.x backend.

## Configuration

- Disable Discontinuity Guard without rebuilding: `hdtSkinnedMeshConfigs/configs.json` → `"guardDiscontinuities": false`.
- Disable GPU simulation: `GPUSMPPhysicsNG/Settings.json` → `"Enabled": false`.
- Settle settings: `Data/SKSE/Plugins/Settle.ini`.

## Pinned source revisions

- Settle 2.0.0: [Flob26/Settle @ 3fa22f3](https://github.com/Flob26/Settle/commit/3fa22f3c56bfd144002369059bae21676559dfca)
- Custom FSMP base: [Flob26/Settle-hdtSMP64 @ 030db06](https://github.com/Flob26/Settle-hdtSMP64/commit/b9364b80257786d2077598ee6eb81af9c8c4ff17)
- Guard reference: [YoucefNabil/FSMP-Discontinuity-Guard @ 2482933](https://github.com/YoucefNabil/FSMP-Discontinuity-Guard/commit/2482933c2aa0e15d679eb9ffbf1696d45992bf42)

## Build verification

A v2 release is considered verified only when the GitHub Actions workflow succeeds, the custom FSMP no longer advertises `MSG_WORLD_COLLISION_INTERFACE`, the GTContactBridge export and Owner API are present, and both packaged DLLs are produced. In-game outfit, sitting, riding, and save-load behavior still requires runtime confirmation in Skyrim.
