# Changelog

All notable releases of the **MoThRA SDK** (`@tsotchkecorp/mothra` and binary distributions) are documented here.

---

## [0.1.0] — 2026-12-09

### Added
- **Portable WebAssembly Policy Core (`mothra_portable_policy.wasm`, `2,784 bytes`):**
  - SHA-256: `1b22af88ad12dc778871922491022229e0acfed24799faf1c751a727a4cf640a`
  - Fail-closed tile VRAM and WebGPU `max_buffer_bytes` admission (`admitTileRaw`).
  - Six-gate certification & upgrade promotion bitmask evaluators (`sixGateCertCheckRaw`, `upgradePromotionCheckRaw`).
  - Peer capacity sizing, unsigned 64-bit LFU/LRU expert eviction scoring (`scoreExpertEvictionRaw`), and lowest-latency/queue peer selection (`selectBestPeerRaw`).
  - Cellular-automata edge conductance, Lyapunov reaction-diffusion migration potential, and hysteresis/cooldown/headroom admission (`caEdgeConductanceRaw`, `caMigrationPotentialRaw`, `caShouldMigrateRaw`).
- **Zero-Dependency ESM & TypeScript SDK (`@tsotchkecorp/mothra`):**
  - `loadMothraPolicyWasm`, `peerCapabilitiesFromWebGPU`, `admitTileWithWasm`, `verifySixGateCertWithWasm`, `evaluateUpgradePromotionWithWasm`, `isHex64`, `decodeBlockMask`.
  - `reconcileCrdtTileReceipts` and `createPeerComputeScheduler`.
  - `planDistributedMoEShards`, `WebGPUExpertBufferPool`, `PeerComputeMoThRAHost`, and WGSL compute shaders (`WGSL_INT4_EXPERT_GEMV`, `WGSL_MOE_WEIGHTED_ACCUM`).
- **Python Native Extension SDK (`mothra==0.1.0` on PyPI):**
  - `mothra-0.1.0-cp312-cp312-macosx_11_0_arm64.whl` (`21 KB`, SHA-256: `254e78394a3495c9b7d72be4eb610e54ec1076aefb567efe3b77249c8ae9b8f4`), compiled native `mothra._core` extension (`-fvisibility=hidden`, exporting only `_PyInit__core`), zero runtime dependencies, and `mothra` CLI (`version`, `admit`, `ca-eval`).
- **Public SDK Documentation & Licensing:**
  - `README.md`, `docs/API_REFERENCE.md`, `docs/ARCHITECTURE.md`, `SECURITY.md`, `LICENSE` (Apache-2.0), `LICENSE-BINARY` (Tsotchke Binary SDK License v1.0), and `NOTICE`.

### Verification
- `7/7` automated SDK unit & adversarial regression tests passing on Node.js 24 (`node --test`), including `500`-round deterministic CA WASM fuzzing and unsigned 64-bit `scoreExpertEvictionRaw` parity checks.
- Fail-closed export & leak-gate verification (`0` leak violations, `0` proprietary source files in package).
