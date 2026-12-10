# MoThRA SDK Architecture

MoThRA is designed around a single principle: **policy decisions must be deterministic, verifiable, and fail-closed across every node in a mesh**, regardless of whether a peer is a browser tab, a laptop GPU, or a multi-GPU server.

---

## 1. What `@tsotchkecorp/mothra` and `mothra` Provide

All low-level admission, certification, eviction, peer-selection, and cellular-automata scheduling kernels are compiled into a single zero-import WebAssembly binary (`mothra_portable_policy.wasm`, `2,784 bytes`) and a bit-exact compiled Python C99 extension (`mothra._core`), paired with zero-dependency serving-policy primitives introduced in `v0.2.0`:

- **Bit-exact cross-runtime parity:** Browsers, Node.js workers, and Python processes execute identical integer, IEEE-754 floating-point, and fail-closed policy rules.
- **Zero supply-chain surface:** Zero external runtime dependencies, zero host WASM imports, and zero embedded debug sections or proprietary engine sources.
- **Fail-closed by default:** Invalid or non-finite inputs, missing 64-hex SHA-256 digests, unmeasured certification gates, physical capacity contradictions, synthetic microsecond benchmark artifacts, unverified sampling claims, or dynamic LRU headroom breaches fail closed immediately.

### Included SDK Layers

1. **Compiled Policy & CA Core (`mothra_portable_policy.wasm` / `mothra._core`):**
   - Tile VRAM & WebGPU `max_buffer_bytes` admission (`admitTileRaw` / `admit_tile`)
   - Six-gate certification & upgrade promotion (`sixGateCertCheckRaw`, `upgradePromotionCheckRaw`)
   - Peer expert capacity sizing, unsigned 64-bit LFU/LRU eviction scoring, and peer selection (`maxExpertsForPeerRaw`, `scoreExpertEvictionRaw`, `selectBestPeerRaw`)
   - Cellular-automata edge conductance, Lyapunov reaction-diffusion migration potential, and hysteresis/cooldown/headroom admission (`caEdgeConductanceRaw`, `caMigrationPotentialRaw`, `caShouldMigrateRaw`)
2. **Serving Policy Layer (`src/serving_policy.mjs` / `mothra.{placement,bench_gate,spec_decode,hotset}` — *v0.2.0*):**
   - **Declarative Bandwidth-Derived Placement:** Derives `fits_hbm`, `hbm_plus_dram`, and `out_of_core_nvme` plans and phase-aware offload modes directly from measured HBM/DRAM/PCIe/NVMe bandwidths and a single `[0, 1]` `gpu_experts_ratio` dial.
   - **Bandwidth-Ceiling & Synthetic-Timing Gate:** Enforces physical `(GB/s * 1e9) / active_bytes_per_token` ceilings, wall-time floors, and trace completeness.
   - **Leviathan Speculative Rejection Sampling & Claim Discipline:** Implements `min(1, p/q)` rejection sampling, normalized positive residuals `max(0, p - q)`, float64 ULP boundary handling, and strict `greedy_equivalence` vs. verified `target_distribution` claim verdicts.
   - **Skew-Gated Selective Hotset Pinning:** Builds self-hashed (`plan_sha256`) per-layer hotset plans strictly from `[0, train_token_count)` while enforcing hard dynamic LRU headroom `>= max(min_dynamic_topk_multiple * top_k, ceil(C * min_dynamic_slot_fraction))`.
3. **WebGPU MoE Runtime (`src/webgpu_moe_runtime.mjs`):**
   - Replicated expert shard planner (`planDistributedMoEShards`)
   - Non-evicting speculative GPU buffer pool (`WebGPUExpertBufferPool`)
   - Peer-aware expert router (`PeerComputeMoThRAHost`)
   - WGSL compute shaders (`WGSL_INT4_EXPERT_GEMV`, `WGSL_MOE_WEIGHTED_ACCUM`)
4. **CRDT Receipt Reconciliation (`src/index.mjs` / `mothra/__init__.py`):**
   - Commutative, associative, idempotent Lamport-clock receipt merging (`reconcileCrdtTileReceipts` / `reconcile_crdt_tile_receipts`)

---

## 2. Integrating with External Mesh Runtimes (PeerCompute / Exopute)

`@tsotchkecorp/mothra` and `mothra` are intentionally transport-agnostic. Networking, encrypted peer-to-peer data planes (such as WebRTC `RTCDataChannel`, WebTransport, or WireGuard-WASM), model weight loading, and distributed training aggregation are provided by the host runtime (for example, PeerCompute / Exopute) which calls into MoThRA SDK for deterministic policy, placement, verification, sharding, and cellular-automata decisions:

```mermaid
flowchart TD
  Host["Host Mesh Runtime (PeerCompute / Exopute / Custom App)\nTransport, Weight Loader, Activation RPC"]
  SDK["MoThRA SDK v0.2.0\nESM+TS & Python • Serving Policies • WebGPU Sharding • CRDT"]
  WASM["Compiled Core (2.7 KiB WASM / native _core)\nAdmission • Six-Gate Cert • Eviction • CA Kernels"]

  Host --> SDK
  SDK --> WASM
```
