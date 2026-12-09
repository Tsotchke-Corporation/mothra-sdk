# MoThRA SDK Architecture

MoThRA is designed around a single principle: **policy decisions must be deterministic, verifiable, and fail-closed across every node in a mesh**, regardless of whether a peer is a browser tab, a laptop GPU, or a multi-GPU server.

---

## 1. What `@tsotchkecorp/mothra` Provides

All core admission, certification, eviction, peer-selection, and cellular-automata scheduling kernels are compiled into a single zero-import WebAssembly binary (`mothra_portable_policy.wasm`, `2,784 bytes`):

- **Bit-exact cross-runtime parity:** Browsers and Node.js workers execute identical integer and IEEE-754 floating-point rules.
- **Zero supply-chain surface:** Zero external runtime dependencies, zero host imports, and zero embedded debug sections.
- **Fail-closed by default:** Invalid or non-finite inputs, missing 64-hex SHA-256 digests, unmeasured certification gates, or VRAM/buffer limit breaches return explicit bitmask block reasons rather than silently proceeding.

### Included SDK Layers

1. **WASM Policy & CA Core (`mothra_portable_policy.wasm`):**
   - Tile VRAM & WebGPU `max_buffer_bytes` admission (`admitTileRaw`)
   - Six-gate certification & upgrade promotion (`sixGateCertCheckRaw`, `upgradePromotionCheckRaw`)
   - Peer expert capacity sizing, unsigned 64-bit LFU/LRU eviction scoring, and peer selection (`maxExpertsForPeerRaw`, `scoreExpertEvictionRaw`, `selectBestPeerRaw`)
   - Cellular-automata edge conductance, Lyapunov reaction-diffusion migration potential, and hysteresis/cooldown/headroom admission (`caEdgeConductanceRaw`, `caMigrationPotentialRaw`, `caShouldMigrateRaw`)
2. **WebGPU MoE Runtime (`src/webgpu_moe_runtime.mjs`):**
   - Replicated expert shard planner (`planDistributedMoEShards`)
   - Non-evicting speculative GPU buffer pool (`WebGPUExpertBufferPool`)
   - Peer-aware expert router (`PeerComputeMoThRAHost`)
   - WGSL compute shaders (`WGSL_INT4_EXPERT_GEMV`, `WGSL_MOE_WEIGHTED_ACCUM`)
3. **CRDT Receipt Reconciliation (`src/index.mjs`):**
   - Commutative, associative, idempotent Lamport-clock receipt merging (`reconcileCrdtTileReceipts`)

---

## 2. Integrating with External Mesh Runtimes (PeerCompute / Exopute)

`@tsotchkecorp/mothra` is intentionally transport-agnostic. Networking, encrypted peer-to-peer data planes (such as WebRTC `RTCDataChannel`, WebTransport, or WireGuard-WASM), model weight loading, and distributed training aggregation are provided by the host runtime (for example, PeerCompute / Exopute) which calls into `@tsotchkecorp/mothra` for deterministic policy, sharding, and cellular-automata decisions:

```mermaid
flowchart TD
  Host["Host Mesh Runtime (PeerCompute / Exopute / Custom App)\nTransport, Weight Loader, Activation RPC"]
  SDK["@tsotchkecorp/mothra SDK\nESM + TypeScript + WebGPU Sharding + CRDT"]
  WASM["mothra_portable_policy.wasm (2.7 KiB)\nAdmission • Six-Gate Cert • Eviction • CA Kernels"]

  Host --> SDK
  SDK --> WASM
```
