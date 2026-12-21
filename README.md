# SettleGTSoftBodyGuard — official FSMP 4.2 beta 2

This branch builds the official Faster HDT-SMP v4.2.0-beta.2 source with the project's GTSoftBody Contact Bridge and FSMP Discontinuity Guard.

## Layout compatibility

SMPFixes reads FSMP's private actor records using fixed offsets and element strides. FSMP 4.2 introduced `std::shared_ptr<ExternalClaim>` inside `ActorManager::PhysicsItem`, expanding the record and shifting the inherited `HeadPart` layout.

The layout-safe patch keeps claim ownership outside those records:

- `PhysicsItem` retains its legacy size of `0x70`.
- `m_physics` remains at offset `0x60`.
- `m_hasDynamicPhysics` remains at offset `0x68`.
- A 32-bit `m_claimHandle` occupies the existing tail padding at offset `0x6C`.
- `Head::HeadPart` remains `0xC8`.
- `ExternalOwnerRegistry` owns the `shared_ptr<ExternalClaim>` objects in a separate handle table.
- Claim handles transfer safely when Armor/HeadPart records move, and are dropped when claims are cleared or records are destroyed.

Compile-time assertions fail the build if these layout contracts change. They do not replace in-game runtime validation.

## Build

GitHub Actions pins official FSMP tag `v4.2.0-beta.2` at:

`DaymareOn/hdtSMP64@a17372c5ae66a95916c26c4f835ac6caeba76e40`

The workflow applies, in order:

1. `patch/fsmp_official_gtbridge_guard.patch`
2. `patch/fsmp_physicsitem_layoutsafe.patch`

The workflow builds the AVX2 DLL and matching PDB, validates the bridge export, Discontinuity Guard config, native `IMeshClaim` API and layout assertions, then uploads `hdtSMP64-FSMP-official-GTBridge-Guard-avx2-with-pdb`.

## Runtime validation still required

Successful compilation proves the pinned source and layout assertions build together. It does not prove that every interaction with the closed-source SMPFixes DLL is safe at runtime. Test with SMPFixes enabled, especially armor/headpart attach and detach, outfit changes, mesh reload, actor cleanup, and save/load transitions.

For the original SMPFixes CTD, compare the same save and scenario with this build against the unmodified official FSMP beta 2 build. Keep the DLL and its matching PDB together.
