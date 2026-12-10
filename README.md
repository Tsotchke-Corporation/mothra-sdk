<p align="center">
  <img src="assets/MoThRA.png" alt="MoThRA — Model Throttling Rank Adaptation" width="720">
</p>

<h1 align="center">MoThRA SDK</h1>

<p align="center">
  <strong>Model Throttling Rank Adaptation — Portable Policy, Declarative Placement, Speculative Rejection Sampling, Skew-Gated Hotset Pinning &amp; Distributed Mesh SDK</strong><br>
  Official public documentation, SDK packages, and verified binary releases from <strong>Tsotchke Corporation</strong>.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@tsotchkecorp/mothra"><img src="https://img.shields.io/npm/v/@tsotchkecorp/mothra.svg" alt="npm"></a>
  <a href="https://pypi.org/project/mothra/"><img src="https://img.shields.io/pypi/v/mothra.svg" alt="PyPI"></a>
  <a href="https://github.com/Tsotchke-Corporation/mothra-sdk/releases"><img src="https://img.shields.io/github/v/release/Tsotchke-Corporation/mothra-sdk?include_prereleases" alt="GitHub Release"></a>
  <img src="https://img.shields.io/badge/wasm-2.7%20KiB-brightgreen.svg" alt="WASM core">
  <img src="https://img.shields.io/badge/dependencies-0-success.svg" alt="Zero dependencies">
</p>

---

## What Is MoThRA?

**MoThRA** (*Model Throttling Rank Adaptation*) is a deterministic policy, residency, and distributed scheduling framework for serving massive Mixture-of-Experts (MoE) AI models across heterogeneous hardware without naively streaming weights from disk.

Instead of relying on brittle heuristics, MoThRA enforces **fail-closed physical capacity, claim-discipline, certification, and caching invariants** across every node in a mesh — from browser WebGPU peers to multi-GPU servers:

- **Portable 2.7 KiB WebAssembly & Native C Core:** Zero-import, deterministic policy and cellular-automata scheduling compiled to a freestanding `.wasm` binary (`2,784 bytes`) and bit-exact native Python extension (`mothra._core`).
- **Declarative Bandwidth-Derived Placement *(v0.2.0)*:** Derives `FITS_HBM`, `HBM_PLUS_DRAM`, and `OUT_OF_CORE_NVME` tiers and phase-dependent `LoadMode` plans directly from measured HBM/DRAM/PCIe/NVMe bandwidths and a single `[0, 1]` `gpu_experts_ratio` dial.
- **Bandwidth-Ceiling & Synthetic-Timing Sanity Gate *(v0.2.0)*:** Fail-closed benchmark gate rejecting microsecond synthetic timings, non-finite/negative wall times, throughput exceeding physical `(GB/s * 1e9) / active_bytes_per_token` ceilings, and unverified lossless claims.
- **Leviathan Speculative Rejection Sampling & Lossless Claim Discipline *(v0.2.0)*:** Exact `min(1, p/q)` rejection sampling with normalized positive residual `max(0, p - q)`, float64 ULP boundary protection, deterministic seed support, and fail-closed claim verdicts (`greedy_equivalence` vs. verified `target_distribution`).
- **Skew-Gated Selective Hotset Pinning *(v0.2.0)*:** Per-layer MoE hotset planning with hard dynamic LRU headroom `max(min_dynamic_topk_multiple * top_k, ceil(C * min_dynamic_slot_fraction))`, zero held-out leakage chronological calibration, and canonical SHA-256 tamper verification.
- **Distributed WebGPU MoE Sharding & CRDT Receipts:** Replicated expert shard placement (`planDistributedMoEShards`), non-evicting speculative GPU buffer pools (`WebGPUExpertBufferPool`), WGSL INT4-g32 compute shaders, and Lamport-clock CRDT receipt reconciliation.

> **Note on Distribution:** `mothra-sdk` hosts the public SDK documentation, Apache-2.0 JS/TS & pure-stdlib Python policy modules, compiled binary releases (`LICENSE-BINARY`), and issue tracker. The full MoThRA internal serving engine source code remains proprietary to Tsotchke Corporation.

---

## Quick Install

### JavaScript / TypeScript / WebGPU (npm)

```bash
npm install @tsotchkecorp/mothra
```

### Python (PyPI — Compiled Native Extension + Zero-Dep Serving Policy Modules)

```bash
pip install mothra
```

Pre-compiled native wheels for **macOS Apple Silicon (`macosx_11_0_arm64`)** and **Linux x86_64 (`manylinux2014_x86_64` / `manylinux1_x86_64`)** across **Python 3.10–3.14** (`10` audited wheels, zero runtime dependencies, zero C source in packages) are published to [PyPI](https://pypi.org/project/mothra/) and attached to [GitHub Releases](https://github.com/Tsotchke-Corporation/mothra-sdk/releases).

---

## Quickstart

### JavaScript / TypeScript (`@tsotchkecorp/mothra@0.2.0`)

```js
import {
  loadMothraPolicyWasm,
  peerCapabilitiesFromWebGPU,
  admitTileWithWasm,
  deriveDeclarativePlacement,
  speculativeRejectionSampleChunk,
  requireBenchmarkGate,
  buildSkewGatedHotsetPlan,
} from "@tsotchkecorp/mothra";

const wasm = await loadMothraPolicyWasm();

// 1. Fail-closed WASM tile admission (VRAM + WebGPU maxBufferSize)
const peer = peerCapabilitiesFromWebGPU({
  peerId: "peer-0",
  vramBudgetBytes: 4 * 1024 ** 3,
  hostRamBudgetBytes: 8 * 1024 ** 3,
});
const admission = admitTileWithWasm(
  wasm,
  {
    tile_id: "0:3",
    model_family: "moe-int4",
    required_vram_bytes: 256 * 1024 ** 2,
    required_buffer_bytes: 128 * 1024 ** 2,
  },
  peer
);

// 2. Declarative hardware-bandwidth-derived placement
const placement = deriveDeclarativePlacement({
  bandwidths: {
    hbmGbps: 3000,
    dramGbps: 200,
    pcieGbps: 32,
    nvmeGbps: 7,
    hbmCapacityBytes: 80 * 1024 ** 3,
    dramCapacityBytes: 256 * 1024 ** 3,
    nvmeCapacityBytes: 1024 * 1024 ** 3,
  },
  phase: "decode",
  numLayers: 16,
  expertsPerLayer: 64,
  denseBytesPerLayer: 128 * 1024 ** 2,
  expertBytes: 128 * 1024 ** 2,
  gpuExpertsRatio: 0.25,
});

// 3. Leviathan et al. speculative rejection sampling (distribution-preserving)
const round = speculativeRejectionSampleChunk(
  [1, 2],
  [{ 1: 0.7, 2: 0.3 }, { 1: 0.4, 2: 0.6 }],
  [{ 1: 0.5, 2: 0.5 }, { 1: 0.4, 2: 0.6 }, { 7: 1.0 }],
  { seed: 42 }
);

console.log({
  admitted: admission.admitted,
  tier: placement.capacity_tier,
  offloadMode: placement.expert_load_mode,
  committed: round.committed_token_ids,
  claimScope: round.lossless_claim_scope,
});
```

### Python (`mothra==0.2.0`)

```python
import mothra

bw = mothra.MeasuredHardwareBandwidths(
    hbm_gbps=3000.0, dram_gbps=200.0, pcie_gbps=32.0, nvme_gbps=7.0,
    hbm_capacity_bytes=80 * 1024**3, dram_capacity_bytes=256 * 1024**3,
)
plan = mothra.derive_declarative_placement(
    bandwidths=bw, phase="decode", num_layers=16, experts_per_layer=64,
    dense_bytes_per_layer=128 * 1024**2, expert_bytes=128 * 1024**2,
    gpu_experts_ratio=0.25,
)
print(plan.capacity_tier.value, plan.expert_load_mode.value)
```

---

## Architecture Overview

```mermaid
flowchart LR
  App["Browser / Node / Python App"] --> SDK["MoThRA SDK v0.2.0\nZero-Dep ESM+TS & Python"]
  SDK --> WASM["Portable C99 / WASM Core\n2.7 KiB Zero-Import Binary"]
  SDK --> Policy["Serving Policy Primitives (v0.2.0)\nPlacement • Bench Gate • Leviathan • Skew Hotset"]
  SDK --> WebGPU["WebGPU MoE Runtime\nWGSL INT4-g32 GEMV + Buffer Pool"]
  SDK --> CRDT["CRDT Receipt Log\nLamport-Clock Reconciliation"]
  WASM --> P1["Tile VRAM & Buffer Admission"]
  WASM --> P2["Six-Gate Cert & Promotion"]
  WASM --> P3["CA Conductance & Hysteresis"]
```

For details on what `@tsotchkecorp/mothra` and `mothra` provide vs. external mesh transport layers, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Documentation

- **[API Reference](docs/API_REFERENCE.md)** — Complete JS/TS SDK, Python SDK, CLI, and raw WASM ABI documentation.
- **[Benchmarks](docs/BENCHMARKS.md)** — Verified 3-model MoE routing skew, transition-reuse prefetch, and skew-gated hotset pinning measurements.
- **[Architecture Guide](docs/ARCHITECTURE.md)** — Separation between SDK policy layers and mesh transport layers.
- **[Changelog](CHANGELOG.md)** — Release history and verified artifact SHA-256 checksums.
- **[Security Policy](SECURITY.md)** — Vulnerability reporting and artifact integrity checks.

---

## Verified SDK Metrics (`v0.2.0`)

| Metric | Verified Result |
| --- | --- |
| Portable WASM binary size | **`2,784 bytes`** (`2.7 KiB`, `0` imports, `0` debug sections) |
| `mothra_portable_policy.wasm` SHA-256 | `1b22af88ad12dc778871922491022229e0acfed24799faf1c751a727a4cf640a` |
| Runtime dependencies (JS & Python) | **`0`** (pure ESM + `.d.ts` + WASM; pure Python stdlib + compiled `mothra._core`) |
| JS/TS SDK test suite (`node --test` + `tsc --strict`, Node 24) | **`12 / 12 PASS`** (including `500`-round CA WASM fuzz + `10,000`-trial Leviathan statistical test + ULP/tamper/A15 gate suites) |
| Python SDK test suite (`pytest` against built `.whl`, Python 3.12) | **`13 / 13 PASS`** (including CLI `version`/`admit`/`ca-eval`/`placement`/`bench-gate`, JS <-> Python RFC 8785 round-trip parity, and zero-third-party AST check) |
| Export & wheel leak-gate verification | **`0` leak violations**, **`0` C source files** in published packages |

---

## Support & Issues

- Open bug reports and SDK feature requests in [GitHub Issues](https://github.com/Tsotchke-Corporation/mothra-sdk/issues).
- Verify downloaded release artifacts against `SHA256SUMS.txt` attached to each [GitHub Release](https://github.com/Tsotchke-Corporation/mothra-sdk/releases).

---

## License

- **Public SDK wrapper, TypeScript definitions, pure-stdlib serving policy modules, and documentation:** **Apache License 2.0** (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
- **Compiled MoThRA binary artifacts** (`mothra_portable_policy.wasm` and compiled Python binary wheels): **Tsotchke Binary SDK License v1.0** — free for personal, academic, open-source mesh, and commercial production use; unmodified redistribution allowed with `NOTICE`; no reverse engineering or standalone competing-service resale (see [LICENSE-BINARY](LICENSE-BINARY)).
- The MoThRA internal serving engine source code remains proprietary to Tsotchke Corporation. "MoThRA" and the MoThRA logo are trademarks of Tsotchke Corporation.
