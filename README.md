<p align="center">
  <img src="assets/MoThRA.png" alt="MoThRA — Model Throttling Rank Adaptation" width="720">
</p>

<h1 align="center">MoThRA SDK</h1>

<p align="center">
  <strong>Model Throttling Rank Adaptation — Portable Policy, WebGPU Sharding &amp; Distributed Mesh SDK</strong><br>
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

**MoThRA** (*Model Throttling Rank Adaptation*) is a deterministic policy, residency, and distributed scheduling framework for serving massive AI models across heterogeneous hardware without naively streaming weights from disk.

Instead of relying on brittle heuristics, MoThRA enforces **fail-closed capacity, certification, and routing invariants** across every node in a mesh — from browser WebGPU peers to multi-GPU hosts:

- **Portable 2.7 KiB WebAssembly Core:** Zero-import, deterministic policy and cellular-automata scheduling compiled to a freestanding `.wasm` binary (`2,784 bytes`) that runs identically across browsers and Node.js.
- **Distributed WebGPU MoE Sharding:** Plans replicated expert placement across heterogeneous GPUs (`planDistributedMoEShards`), manages LFU/LRU GPU buffer pools with non-evicting speculative fills (`WebGPUExpertBufferPool`), and ships WGSL INT4-g32 compute shaders.
- **Cellular-Automata (CA) Scheduling Kernels:** Deterministic WASM kernels for link conductance, Lyapunov reaction-diffusion migration potential, and hysteresis-gated admission.
- **Six-Gate Certification & CRDT Receipts:** Bitmask-verified promotion gates paired with commutative, associative, idempotent Lamport-clock receipt reconciliation.

> **Note on Distribution:** `mothra-sdk` hosts the public SDK documentation, Apache-2.0 JS/TS bindings, compiled binary releases (`LICENSE-BINARY`), and issue tracker. The full MoThRA internal serving engine source code remains proprietary to Tsotchke Corporation.

---

## Quick Install

### JavaScript / TypeScript / WebGPU (npm)

```bash
npm install @tsotchkecorp/mothra
```

### Python (PyPI — Compiled Native Extension)

```bash
pip install mothra
```

Pre-compiled native wheel (`mothra-0.1.0-cp312-cp312-macosx_11_0_arm64.whl`, zero runtime dependencies, zero C source in package) is live on [PyPI](https://pypi.org/project/mothra/) and attached to [GitHub Releases](https://github.com/Tsotchke-Corporation/mothra-sdk/releases). Linux `manylinux_x86_64` and additional Python version wheels will follow in `v0.1.1`.

---

## Quickstart

```js
import {
  loadMothraPolicyWasm,
  peerCapabilitiesFromWebGPU,
  admitTileWithWasm,
  planDistributedMoEShards,
  PeerComputeMoThRAHost,
} from "@tsotchkecorp/mothra";

const wasm = await loadMothraPolicyWasm();

// 1. Describe WebGPU peers (pass a live GPUDevice in browsers)
const peers = Array.from({ length: 4 }, (_, i) =>
  peerCapabilitiesFromWebGPU({
    peerId: `peer-${i}`,
    vramBudgetBytes: 4 * 1024 ** 3,
    hostRamBudgetBytes: 8 * 1024 ** 3,
  })
);

// 2. Fail-closed tile admission (VRAM + WebGPU maxBufferSize)
const admission = admitTileWithWasm(
  wasm,
  {
    tile_id: "0:3",
    model_family: "moe-int4",
    required_vram_bytes: 256 * 1024 ** 2,
    required_buffer_bytes: 128 * 1024 ** 2,
  },
  peers[0]
);
console.log("Admitted:", admission.admitted, admission.block_reasons);

// 3. Replicated distributed MoE shard planning & routing
const plan = planDistributedMoEShards(wasm, {
  modelId: "moe-demo-4bit",
  modelFamily: "moe-int4",
  numLayers: 8,
  expertsPerLayer: 4,
  expertBytes: 64 * 1024 ** 2,
  peers,
  replicationFactor: 2,
});
const host = new PeerComputeMoThRAHost(wasm, { localPeerId: "peer-0", shardPlan: plan });
console.log("Route:", host.routeExpert(0, 3));
// => { expert_key: "0:3", selected_peer_id: "peer-...", available: true, replica_count: 2 }

// 4. Cellular-automata link conductance & migration potential
const conductance = wasm.caEdgeConductanceRaw(1.0, 100.0, 12.0);
const potential = wasm.caMigrationPotentialRaw(
  0.92, 0.25, 0.40, 0.20, 0.80, 64.0, 100.0, 1.0, 0.25, 0.30, 0.10
);
const migrate = wasm.caShouldMigrateRaw(
  potential, 0.15, 1, 0, 64n * 1024n * 1024n, 512n * 1024n * 1024n, 0.25, 0.10, 0.85
) === 1;

console.log({ conductance, potential, migrate });
```

---

## Architecture Overview

```mermaid
flowchart LR
  App["Browser / Node / PeerCompute App"] --> SDK["@tsotchkecorp/mothra\nZero-Dep ESM + TypeScript SDK"]
  SDK --> WASM["mothra_portable_policy.wasm\n2.7 KiB Zero-Import Core"]
  SDK --> WebGPU["WebGPU MoE Runtime\nWGSL INT4-g32 GEMV + Buffer Pool"]
  SDK --> CRDT["CRDT Receipt Log\nLamport-Clock Reconciliation"]
  WASM --> P1["Tile VRAM & Buffer Admission"]
  WASM --> P2["Six-Gate Cert & Promotion"]
  WASM --> P3["CA Conductance & Hysteresis"]
```

For details on what `@tsotchkecorp/mothra` provides vs. external PeerCompute / Exopute transport layers, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Documentation

- **[API Reference](docs/API_REFERENCE.md)** — Complete JS/TS SDK and raw WASM ABI documentation.
- **[Architecture Guide](docs/ARCHITECTURE.md)** — Separation between SDK primitives and mesh transport layers.
- **[Changelog](CHANGELOG.md)** — Release history and verified artifact SHA-256 checksums.
- **[Security Policy](SECURITY.md)** — Vulnerability reporting and artifact integrity checks.

---

## Verified SDK Metrics

| Metric | Verified Result |
| --- | --- |
| Portable WASM binary size | **`2,784 bytes`** (`2.7 KiB`, `0` imports, `0` debug sections) |
| `mothra_portable_policy.wasm` SHA-256 | `1b22af88ad12dc778871922491022229e0acfed24799faf1c751a727a4cf640a` |
| Runtime dependencies | **`0`** (pure ESM + TypeScript declarations + WebAssembly) |
| Automated SDK test suite (`node --test`, Node 24) | **`7 / 7 PASS`** (including `500`-round deterministic CA WASM fuzz + fail-closed `NaN`/`u64`/CRDT regression suite) |

---

## Support & Issues

- Open bug reports and SDK feature requests in [GitHub Issues](https://github.com/Tsotchke-Corporation/mothra-sdk/issues).
- Verify downloaded release artifacts against `SHA256SUMS.txt` attached to each [GitHub Release](https://github.com/Tsotchke-Corporation/mothra-sdk/releases).

---

## License

- **Public SDK wrapper, TypeScript definitions, and documentation:** **Apache License 2.0** (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
- **Compiled MoThRA binary artifacts** (`mothra_portable_policy.wasm` and compiled Python binary wheels): **Tsotchke Binary SDK License v1.0** — free for personal, academic, open-source mesh, and commercial production use; unmodified redistribution allowed with `NOTICE`; no reverse engineering or standalone competing-service resale (see [LICENSE-BINARY](LICENSE-BINARY)).
- The MoThRA internal serving engine source code remains proprietary to Tsotchke Corporation. "MoThRA" and the MoThRA logo are trademarks of Tsotchke Corporation.
