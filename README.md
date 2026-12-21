# Settle + GTSoftBody + FSMP Discontinuity Guard + GPUSMP Owner API

> **Migration status:** the current `main` build is the legacy combined Settle 1.x / custom-FSMP architecture. It is **not yet the Settle 2.0 architecture**. See [MIGRATION_V2.md](MIGRATION_V2.md) for the v2 target and release gates.

## Current main-branch build (legacy)

Base: [Flob26/Settle-hdtSMP64](https://github.com/Flob26/Settle-hdtSMP64) at `b9364b80257786d2077598ee6eb81af9c8c4ff17` (FSMP 4.1.1 + Settle 1.x fork, horse support).

Patch: `patch/settle_bridge_guard_layoutsafe.patch`

- GTSoftBody contact bridge producer and ABI v1.1 core.
- FSMP Discontinuity Guard, with guard state kept outside layout-sensitive FSMP classes.
- Upstream mesh-owner API / frame-event integration (Plugin API 2.2.0) for GPUSMPPhysicsNG.
- Layout assertions for Banner Physics and SMPFixes compatibility.
- AVX2 + PDB build.

The current workflow still produces the legacy artifact:

`hdtSMP64-Settle-GTBridge-Guard-Owner-avx2-with-pdb`

Do not interpret this artifact as a Settle 2.0 release. The legacy FSMP fork exposes the Settle 1.x `WorldCollisionAPI`; Settle 2.0 detects that interface and can select its legacy fork mode instead of the new official-FSMP backend.

## Target v2 architecture

- **Settle 2.0** is installed as its own `Settle.dll` plugin and uses the official Faster HDT-SMP backend.
- **Official Faster HDT-SMP** is the normal base; Settle no longer requires a modified `hdtsmp64.dll`.
- **FSMP custom extension** remains optional for GTSoftBody and GPUSMP functionality only. It must not expose the legacy Settle 1.x `WorldCollisionAPI`.
- **FSMP Discontinuity Guard** remains integrated.
- **Layout compatibility** remains mandatory; guard settings/state must not grow `SkyrimSystem` or `SkyrimPhysicsWorld`.
- No Collision Only variant and no Settle-specific Clothing Clipping Fix compatibility package.

The extension DLL/PDB may remain an AVX2-specific build. Settle's `Settle.dll` is independent of that CPU-specific build.

## Build and usage (current legacy workflow)

1. Upload the repository contents to GitHub.
2. Run **Actions → Build hdtSMP64**.
3. Download `hdtSMP64-Settle-GTBridge-Guard-Owner-avx2-with-pdb`.
4. Keep `hdtSMP64.dll` and `hdtSMP64.pdb` together when using the legacy build.
5. Install GPUSMPPhysicsNG separately.

These steps describe the current legacy artifact only. Follow [MIGRATION_V2.md](MIGRATION_V2.md) for the planned v2 packaging and validation contract.

## Runtime switches

- Disable the Guard without rebuilding: `hdtSkinnedMeshConfigs/configs.json` → `"guardDiscontinuities": false`.
- Disable GPU simulation: `GPUSMPPhysicsNG/Settings.json` → `"Enabled": false`.

## Compatibility references

- [Settle 2.0](https://github.com/Flob26/Settle)
- [FSMP Discontinuity Guard](https://github.com/YoucefNabil/FSMP-Discontinuity-Guard)
- [GTContactBridge core](bridge_core/README.md)
- [Migration v2 contract](MIGRATION_V2.md)
