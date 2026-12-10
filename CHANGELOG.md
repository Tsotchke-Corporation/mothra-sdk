# Changelog

All notable releases of the **MoThRA SDK** (`@tsotchkecorp/mothra`, `mothra` on PyPI, and binary distributions) are documented here.

---

## [0.2.1] — 2026-12-10

### Added
- **Multi-Platform Python Wheels (`mothra==0.2.1` on PyPI, `requires-python >= 3.10`):**
  - Expanded PyPI distribution from single-interpreter macOS cp312 to **10 verified native wheels** covering **Python 3.10, 3.11, 3.12, 3.13, and 3.14** across **macOS Apple Silicon (`macosx_11_0_arm64`)** and **Linux x86_64 (`manylinux1_x86_64` / `manylinux2014_x86_64` / `manylinux_2_17_x86_64` / `manylinux_2_5_x86_64`)**:
    - `mothra-0.2.1-cp310-cp310-macosx_11_0_arm64.whl` — SHA-256: `eee66258fc3e0d61b262e1594c5695a44f1ed858a090993793443708eacfbab8`
    - `mothra-0.2.1-cp311-cp311-macosx_11_0_arm64.whl` — SHA-256: `2fb041f088b78ea4a33aa230505244c07d3d2add5de4cea4f3b476856dc7ea3e`
    - `mothra-0.2.1-cp312-cp312-macosx_11_0_arm64.whl` — SHA-256: `b6fe7f7cf9f36362c4deeaa66bae78c6558e42fc050b3cc535e5f16dca4e02a1`
    - `mothra-0.2.1-cp313-cp313-macosx_11_0_arm64.whl` — SHA-256: `1e289da9c6695f13e23be26cd0fd9d5af4da1fe069358a60922c62f474c05633`
    - `mothra-0.2.1-cp314-cp314-macosx_11_0_arm64.whl` — SHA-256: `cb6deeb604a980fdd0c2ea9601e3fc5a496482d5631f095a1446784767d93ddf`
    - `mothra-0.2.1-cp310-cp310-manylinux1_x86_64.manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_5_x86_64.whl` — SHA-256: `c21d50b0a1b11f1c53f0d6988c3734c740dcde8b832070e55455b9faf1f49db1`
    - `mothra-0.2.1-cp311-cp311-manylinux1_x86_64.manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_5_x86_64.whl` — SHA-256: `26695c37adabe58f20de1031d001b538c78651ae457f507bd526b8227feb3fa5`
    - `mothra-0.2.1-cp312-cp312-manylinux1_x86_64.manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_5_x86_64.whl` — SHA-256: `0d9d2d6c962ccc7aec27d53625db2c2b2d751e4fe8da981eecaf1e4af55c427b`
    - `mothra-0.2.1-cp313-cp313-manylinux1_x86_64.manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_5_x86_64.whl` — SHA-256: `5b3207d6bb5b981702ccdee82192c480e94a3304b6d7062a1e1416f9d9baae07`
    - `mothra-0.2.1-cp314-cp314-manylinux1_x86_64.manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_5_x86_64.whl` — SHA-256: `9bd3473cf7901872cbed5bfa6c5718e076694413d3e06a81f0cfb405b9f78be2`
  - Every macOS wheel is verified `LC_BUILD_VERSION minos=11.0`, exporting only `_PyInit__core` (symtab + dyld export trie), `0` local symbols, `0` `LC_RPATH`, linking only `/usr/lib/libSystem.B.dylib`.
  - Every Linux wheel is compiled and `auditwheel`-repaired in official `manylinux2014_x86_64` with `-Wl,--strip-all -Wl,--exclude-libs,ALL -Wl,--as-needed -fno-math-errno`, `0` `.symtab`, `0` `RPATH`/`RUNPATH`, and `0` shared library (`DT_NEEDED`) dependencies.
  - All `10 / 10` wheels passed fail-closed cross-platform binary/metadata/license/`RECORD`/leak audits and isolated virtual environment `pytest` verification.

---

## [0.2.0] — 2026-12-09

### Added
- **Zero-Dependency Serving Policy Primitives (Exact JS/TS + Python Parity):**
  - **Declarative Hardware-Bandwidth-Derived Placement:** `DECLARATIVE_PLACEMENT_SCHEMA`, `ExecutionPhase`, `CapacityTier` (`fits_hbm`, `hbm_plus_dram`, `out_of_core_nvme`), `LoadMode`, `classifyCapacityTier` / `MeasuredHardwareBandwidths.classify_capacity_tier`, `deriveDeclarativePlacement` / `derive_declarative_placement`, and `validateDeclarativePlacementPlan` / `validate_declarative_placement_plan` with fail-closed physical capacity bounds and a single `[0, 1]` `gpu_experts_ratio` dial.
  - **Bandwidth-Ceiling & Synthetic-Timing Benchmark Sanity Gate:** `DEFAULT_MAX_PLAUSIBLE_TPS`, `DEFAULT_MIN_PLAUSIBLE_WALL_SEC`, `computeBandwidthCeilingTps` / `compute_bandwidth_ceiling_tps`, `benchmarkGateFromTrace` / `benchmark_gate_from_trace`, and `requireBenchmarkGate` / `require_benchmark_gate` — fail-closed against synthetic microsecond timings, NaN/Inf/negative wall times, and throughput exceeding hardware bandwidth ceilings.
  - **Leviathan et al. (arXiv:2211.17192) Speculative Rejection Sampling & Lossless Claim Discipline:** `DECODE_MODE`, `ACCEPTANCE_MODE`, `CLAIM_SCOPE`, `evaluateLosslessClaim` / `evaluate_lossless_claim`, `validateProbabilityDistribution` / `validate_probability_distribution`, `computeResidualDistribution` / `compute_residual_distribution`, `sampleFromDistribution` / `sample_from_distribution`, `speculativeRejectionSampleChunk` / `speculative_rejection_sample_chunk`, and `runSpeculativeSamplingDecode` / `run_speculative_sampling_decode` — with exact `min(1, p/q)` rejection sampling, order-independent renormalization, float64 ULP boundary handling, deterministic PRNG seeds, and fail-closed sampling claim discipline.
  - **Skew-Gated Selective Hotset Pinning:** `SKEW_GATED_HOTSET_PLAN_SCHEMA`, `DEFAULT_SKEW_GATED_POLICY` / `SkewGatedHotsetPolicy`, `simulateLayerPinnedLru` / `simulate_layer_pinned_lru`, `buildSkewGatedHotsetPlan` / `build_skew_gated_hotset_plan`, and `validateSkewGatedHotsetPlan` / `validate_skew_gated_hotset_plan` — enforcing hard dynamic LRU headroom `max(min_dynamic_topk_multiple * top_k, ceil(C * min_dynamic_slot_fraction))`, zero held-out leakage internal chronological fit/cal splitting, and browser/Node-compatible pure-JS & stdlib-Python canonical SHA-256 digests.
- **JavaScript / TypeScript SDK (`@tsotchkecorp/mothra@0.2.0`):**
  - Added `src/serving_policy.mjs` (re-exported from `src/index.mjs`, fully typed under `tsc --strict` in `src/index.d.ts`, zero Node-only imports so it runs identically in browsers and Node.js >= 20).
  - Added `test/mothra_v020_policy.test.mjs` covering all four new subsystems (including 10,000-trial statistical Leviathan distribution test, float64 ULP boundary drift, synthetic timing rejection, tier contradiction checks, and SHA-256 tamper rejection).
- **Python Native Extension SDK (`mothra==0.2.0` on PyPI):**
  - `mothra-0.2.0-cp312-cp312-macosx_11_0_arm64.whl` (`45.0 KB`, SHA-256: `f09d4c3d33aa5cb207ade5574c04eaa8f08c70d806837c58a6f59ab2573029e0`), retaining the `-fvisibility=hidden` + `-Wl,-x` compiled `mothra._core` extension exporting only `_PyInit__core` (`0` local symbols, `0` `LC_RPATH`), with zero runtime dependencies.
  - Added pure-stdlib modules `mothra/placement.py`, `mothra/bench_gate.py`, `mothra/spec_decode.py`, and `mothra/hotset.py`, all re-exported cleanly from `mothra`.
  - Extended `mothra` CLI with `placement` and `bench-gate` subcommands alongside `version`, `admit`, and `ca-eval`.
- **Public Documentation & Benchmarks:**
  - Added [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) documenting verified 3-model MoE routing skew, transition-reuse prefetch, and skew-gated hotset pinning benchmarks (`OLMoE-1B-7B`, `Qwen3.6-35B-A3B`, `384-Expert Top-8 MoE (60L x 384E)`).
  - Updated `README.md`, `docs/API_REFERENCE.md`, and `docs/ARCHITECTURE.md` for `v0.2.0`.

### Verification
- **`12 / 12` PASS** on Node.js 24 (`node --test test/*.test.mjs`) + strict TypeScript check (`tsc --noEmit --strict src/index.d.ts`).
- **`13 / 13` PASS** on Python 3.12 (`pytest` executed directly against the built `.whl`, including CLI tests, RFC 8785 cross-language JS <-> Python SHA-256 round-trip parity, and zero-third-party AST verification).
- Fail-closed export & wheel leak-gate verification (`0` leak violations across `public-sdk/`, npm tarball, and `.whl`; `0` C source files in published packages; byte-for-byte license parity verified).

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
