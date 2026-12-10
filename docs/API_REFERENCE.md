# MoThRA SDK API Reference (`@tsotchkecorp/mothra` & `mothra` v0.2.0)

This document covers every public export from `@tsotchkecorp/mothra` (ESM + strict TypeScript declarations in `src/index.d.ts`) and its matching pure-stdlib + native-extension Python counterpart (`mothra==0.2.0`).

---

## 1. Loading the WebAssembly Core

### `loadMothraPolicyWasm(source?)`

Instantiates `mothra_portable_policy.wasm` (`2,784 bytes`, zero external imports), validates all 9 required WASM exports, and returns a frozen `MothraPolicyWasm` object.

- **`source`** *(optional)*:
  - `undefined`: loads the bundled `wasm/mothra_portable_policy.wasm` automatically in Node.js (`fs/promises`) or browsers (`fetch`).
  - `Uint8Array | ArrayBuffer`: instantiates directly from bytes.
  - `string | URL`: resolves relative to `import.meta.url` (or uses the `URL` directly) and loads via `file:` or `fetch`.
  - Any other value throws `TypeError` fail-closed.

```js
import { loadMothraPolicyWasm } from "@tsotchkecorp/mothra";
const wasm = await loadMothraPolicyWasm();
console.log(wasm.byteLength); // 2784
```

---

## 2. Utilities & Constants

### `isHex64(value)`

Returns `true` iff `value` is a 64-character hexadecimal string (`/^[0-9a-fA-F]{64}$/`).

### `decodeBlockMask(mask)`

Converts a numeric `MOTHRA_BLOCK_BITS` bitmask into an array of human-readable reason strings (`"invalid_arg"`, `"target_uncertified"`, `"rollback_weights_sha256_invalid"`, `"tps_below_floor"`, `"forgetting_delta_exceeded"`, `"vram_budget_exceeded"`, `"webgpu_max_buffer_exceeded"`). Non-finite inputs return `["invalid_arg"]`.

### `MOTHRA_BLOCK_BITS`

| Constant | Bit | Meaning |
| --- | --- | --- |
| `OK` | `0` | Admitted / eligible |
| `INVALID_ARG` | `1 << 0` | Invalid, negative, or non-finite input |
| `TARGET_UNCERTIFIED` | `1 << 1` | Six-gate certification failed |
| `ROLLBACK_INVALID` | `1 << 2` | Missing or invalid 64-hex rollback SHA-256 |
| `TPS_REGRESSION` | `1 << 3` | Throughput below speedup floor |
| `FORGETTING_BREACH` | `1 << 4` | Forgetting delta exceeded ceiling |
| `VRAM_EXCEEDED` | `1 << 5` | Required VRAM exceeds peer budget |
| `WEBGPU_BUFFER_EXCEEDED` | `1 << 6` | Required buffer exceeds WebGPU `max_buffer_bytes` |

---

## 3. Policy & Certification Functions

### `peerCapabilitiesFromWebGPU(opts)`

Normalizes a WebGPU `GPUDevice` (or manual hardware config) into a `PeerComputeNodeCapabilities` descriptor (`schema: "mothra.peercompute_node_capabilities.v1"`).

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `peerId` | `string` | *(required)* | Unique peer identifier. |
| `vramBudgetBytes` | `number` | *(required)* | Available VRAM budget in bytes. |
| `gpuDevice` | `GPUDevice \| null` | `null` | Optional WebGPU device; computes `Math.min(maxBufferSize, maxStorageBufferBindingSize)` when both are present (falls back to `256 MiB`). |
| `hostRamBudgetBytes` | `number` | `0` | Informational host RAM budget metadata in bytes. |
| `supportsWebGpu` | `boolean` | `Boolean(gpuDevice)` | Explicit override for advertised WebGPU support. |
| `supportsWasmSimd` | `boolean` | `true` | Advertised WASM SIMD support. |
| `transport` | `string` | `"webrtc-datachannel"` | Transport identifier. |

### `admitTileWithWasm(wasm, tile, peer, opts?)`

Fail-closed admission check backed by compiled WebAssembly. Enforces per-peer VRAM budget (`required_vram_bytes <= vram_budget_bytes`), WebGPU max buffer limit (`required_buffer_bytes <= max_buffer_bytes`), and optional caller-supplied `opts.blockedModelFamilies`.

- Non-finite, negative, or nullish inputs fail closed with `{ admitted: false, wasm_block_mask: MOTHRA_BLOCK_BITS.INVALID_ARG, block_reasons: ["invalid_arg"] }`.
- Note: `host_ram_budget_bytes` is passed through the ABI as metadata and is not currently enforced as a hard admission ceiling by the WASM core.

### `verifySixGateCertWithWasm(wasm, manifest)`

Validates a certification manifest against the compiled WASM core:
- `weights_sha256` must pass `isHex64`.
- `gates` must contain between `1` and `16` entries, and **every** entry in `gates` must have both `measured: true` and `passed: true`.
- When `lossless_bit_exact` is `false` (default), `gates.length` must also be `>= required_gate_count` (default `6`). When `lossless_bit_exact` is `true`, a bit-exact lossless artifact with `>= 1` passing measured gate is accepted without requiring `required_gate_count` gates.
- Nullish manifests, `gates.length === 0`, or `gates.length > 16` fail closed (`certified: false`).

### `evaluateUpgradePromotionWithWasm(wasm, req, opts?)`

Evaluates whether a candidate model upgrade may be promoted:
- `req.model_family` is checked against optional `opts.blockedModelFamilies`.
- `req.target_cert` must pass `verifySixGateCertWithWasm`.
- `req.rollback_weights_sha256` must pass `isHex64`.
- `candidate_tps / baseline_tps >= min_speedup_ratio` (default `0.95`, must be `> 0`).
- `forgetting_delta <= max_forgetting_delta` (default `0.01`, must be `>= 0`).

---

## 4. CRDT Receipt Reconciliation & Scheduler

### `reconcileCrdtTileReceipts(receipts)`

Commutative, associative, idempotent merge over `TileReceipt[]` (`{ tile_id, lamport_clock, receipt_sha256, status, peer_id? }`).
- Malformed receipts (empty `tile_id`, non-finite or negative `lamport_clock`, or non-64-hex `receipt_sha256`) are dropped fail-closed.
- Higher `lamport_clock` wins; ties break deterministically by lexicographically larger `receipt_sha256`.

### `createPeerComputeScheduler(wasm, { peer, blockedModelFamilies? })`

Creates a stateful peer helper exposing:
- `peer` — the bound `PeerComputeNodeCapabilities`.
- `admit(tile)` — calls `admitTileWithWasm` for the bound peer.
- `ingestReceipts(incoming)` — merges incoming receipts via `reconcileCrdtTileReceipts`.
- `snapshot()` — returns a shallow copy of the deterministic receipt log.

---

## 5. Distributed WebGPU MoE Sharding & WGSL Shaders

### `planDistributedMoEShards(wasm, opts)`

Plans replicated MoE expert placement across heterogeneous WebGPU peers while enforcing each peer's VRAM headroom (`headroomBps`, default `8500` = 85%) and `max_buffer_bytes`. Expert keys use `"<layer>:<expert>"` (e.g., `"0:3"`). Non-positive or non-finite parameters fail closed with `feasible: false, reason: "invalid_sharding_parameters"`.

### `WebGPUExpertBufferPool`

- `new WebGPUExpertBufferPool(wasm, { maxSlots, maxBufferBytes, gpuDevice? })` — validates positive integer `maxSlots` and `maxBufferBytes`.
- `ensureExpert(expertKey, { byteSize, pinned?, speculative? })` — returns `{ hit, evicted, skippedSpeculativeFill?, entry }`. Uses unsigned 64-bit WASM `scoreExpertEvictionRaw` LFU/LRU scoring and prevents speculative prefetches from evicting confirmed or pinned experts.

### `PeerComputeMoThRAHost`

Routes expert activations to the lowest-latency, lowest-queue online replica using WASM `selectBestPeerRaw`:
- `updatePeerStatus(peerId, { online, rttMs?, queueDepth? })` — marks peers with non-finite or negative `rttMs`/`queueDepth` offline fail-closed.
- `routeExpert(layer, expert)` — returns `{ expert_key: "${layer}:${expert}", selected_peer_id, available, replica_count }`.
- `initWebGPUPipelines(device?)` — compiles `WGSL_INT4_EXPERT_GEMV` and `WGSL_MOE_WEIGHTED_ACCUM` on a `GPUDevice`.
- `reconcileReceipts(incoming)` — merges receipts via `reconcileCrdtTileReceipts`.

### `WGSL_INT4_EXPERT_GEMV` / `WGSL_MOE_WEIGHTED_ACCUM`

Ready-to-compile WebGPU WGSL compute shader strings for INT4-g32 affine expert GEMV and Top-K weighted expert output accumulation.

---

## 6. Raw WASM ABI (`MothraPolicyWasm`)

| Method | Signature | Returns |
| --- | --- | --- |
| `admitTileRaw` | `(reqVram: bigint, reqBuf: bigint, peerVram: bigint, peerHostRam: bigint, peerMaxBuf: bigint)` | `number` (`MOTHRA_BLOCK_BITS` mask) |
| `sixGateCertCheckRaw` | `(measuredMask: number, passedMask: number, gateCount: number, requiredGateCount: number, losslessBitExact: number, weightsShaValid: number)` | `number` (`1` = certified, `0` = blocked) |
| `upgradePromotionCheckRaw` | `(targetCertified: number, rollbackShaValid: number, candidateTps: number, baselineTps: number, forgettingDelta: number, minSpeedupRatio: number, maxForgettingDelta: number)` | `number` (`MOTHRA_BLOCK_BITS` mask) |
| `maxExpertsForPeerRaw` | `(peerVramBudgetBytes: bigint, peerMaxBufferBytes: bigint, expertBytes: bigint, headroomBps: number)` | `number` (max expert slots) |
| `scoreExpertEvictionRaw` | `(hitCount: number, recencyTick: number, pinned: number, speculativeUnconfirmed: number)` | `bigint` (unsigned `u64`; lower = evict first; `2^64 - 1` = pinned) |
| `selectBestPeerRaw` | `(aOnline: number, aRttMs: number, aQueueDepth: number, bOnline: number, bRttMs: number, bQueueDepth: number)` | `number` (`1` = A, `2` = B, `0` = neither) |
| `caEdgeConductanceRaw` | `(linkTierWeight: number, bwMbps: number, rttMs: number)` | `number` (conductance $\ge 0$) |
| `caMigrationPotentialRaw` | `(srcPressure: number, dstPressure: number, coactAffinity: number, srcGravity: number, dstGravity: number, slabMb: number, bwMbps: number, alpha: number, beta: number, gamma: number, delta: number)` | `number` (migration potential) |
| `caShouldMigrateRaw` | `(potential: number, hysteresis: number, dstOnline: number, cooldownTicks: number, slabBytes: bigint, dstHeadroomBytes: bigint, dstPressure: number, deltaPressure: number, maxPressure: number)` | `number` (`1` = migrate, `0` = hold) |

---

## 7. Declarative Hardware-Bandwidth-Derived Placement *(v0.2.0)*

Zero-dependency fail-closed placement rules (`src/serving_policy.mjs` / `mothra.placement`).

### Constants & Types
- **`DECLARATIVE_PLACEMENT_SCHEMA`** = `"mothra.declarative_placement.v1"`
- **`ExecutionPhase`**: `PREFILL` (`"prefill"`), `DECODE` (`"decode"`)
- **`CapacityTier`**: `FITS_HBM` (`"fits_hbm"`), `HBM_PLUS_DRAM` (`"hbm_plus_dram"`), `OUT_OF_CORE_NVME` (`"out_of_core_nvme"`)
- **`LoadMode`**: `HBM_RESIDENT` (`"hbm_resident"`), `DRAM_PINNED` (`"dram_pinned"`), `PCIE_DEMAND_STREAM` (`"pcie_demand_stream"`), `NVME_MMAP_DEMAND` (`"nvme_mmap_demand"`), `CPU_OFFLOAD_COMPUTE` (`"cpu_offload_compute"`)
- **`DeclarativePlacementError`**: Thrown/raised fail-closed on invalid bandwidths, physical tier contradictions, budget overflows, or tampered plans.

### Functions
- **`classifyCapacityTier(bandwidths, totalModelBytes, opts?)`** *(Python: `MeasuredHardwareBandwidths.classify_capacity_tier(...)`)* — derives `fits_hbm`, `hbm_plus_dram`, or `out_of_core_nvme` from usable HBM (`floor(hbm_capacity * hbm_safety_fraction) - kv_and_activation_reserve_bytes`), DRAM, and optional NVMe capacities. Fails closed if `totalModelBytes` exceeds combined HBM + DRAM + NVMe capacity or reserve exceeds safe HBM budget.
- **`deriveDeclarativePlacement(opts)`** *(Python: `derive_declarative_placement(...)`)* — derives per-layer dense and expert `LoadMode` placement using measured HBM/DRAM/PCIe/NVMe bandwidths, execution phase (`prefill` vs. `decode`), and an optional `[0.0, 1.0]` `gpuExpertsRatio` / `gpu_experts_ratio` dial. Fails closed if a caller declares a tighter `capacityTier` than physically feasible or requests more GPU expert slots than remaining HBM allows.
- **`validateDeclarativePlacementPlan(plan)`** *(Python: `validate_declarative_placement_plan(plan)`)* — fail-closed invariant checker verifying schema, HBM budget compliance, contiguous layer indexing, per-layer expert slot conservation, `HBM_RESIDENT` consistency, and aggregate totals.

---

## 8. Bandwidth-Ceiling & Synthetic-Timing Sanity Gate *(v0.2.0)*

Fail-closed benchmark gate (`src/serving_policy.mjs` / `mothra.bench_gate`) rejecting synthetic microsecond timings, invalid wall times, throughput exceeding physical bandwidth ceilings, and unverified sampling lossless claims.

### Constants & Functions
- **`DEFAULT_MAX_PLAUSIBLE_TPS`** = `10000.0`
- **`DEFAULT_MIN_PLAUSIBLE_WALL_SEC`** = `1e-3`
- **`computeBandwidthCeilingTps(hardwareBandwidthGbps, activeBytesPerToken)`** *(Python: `compute_bandwidth_ceiling_tps(...)`)* — returns `(hardwareBandwidthGbps * 1e9) / activeBytesPerToken`; fails closed on non-finite or `<= 0` inputs.
- **`benchmarkGateFromTrace(trace, opts?)`** *(Python: `benchmark_gate_from_trace(...)`)* — validates required trace fields (`verifier.available`, `performance.*`), enforces physical hardware bandwidth ceiling (`hardwareBandwidthGbps` + `activeBytesPerToken`) and minimum wall-time floor (`minPlausibleWallSec`, unless `allowSyntheticTiming: true`), and integrates `evaluateLosslessClaim`.
- **`requireBenchmarkGate(trace, opts?)`** *(Python: `require_benchmark_gate(...)`)* — calls `benchmarkGateFromTrace` and throws/raises with detailed `missing=...; sanity=...; claim=...` diagnostics when `ok` is `false`.

---

## 9. Leviathan Speculative Rejection Sampling & Lossless Claim Discipline *(v0.2.0)*

Exact distribution-preserving speculative rejection sampling (`arXiv:2211.17192`) and fail-closed lossless claim governance (`src/serving_policy.mjs` / `mothra.spec_decode`).

### Constants
- **`DECODE_MODE`**: `GREEDY` (`"greedy"`), `SAMPLING` (`"sampling"`) *(Python: `DECODE_MODE_GREEDY`, `DECODE_MODE_SAMPLING`)*
- **`ACCEPTANCE_MODE`**: `EXACT` (`"exact"`), `GREEDY` (`"greedy"`), `TARGET_DISTRIBUTION` (`"target_distribution"`)
- **`CLAIM_SCOPE`**: `GREEDY_EQUIVALENCE` (`"greedy_equivalence"`), `TARGET_DISTRIBUTION` (`"target_distribution"`), `REFUSED` (`"refused"`)

### Functions
- **`evaluateLosslessClaim(opts?)`** *(Python: `evaluate_lossless_claim(...)`)* — scopes greedy exact decode to `"greedy_equivalence"`; refuses sampling lossless claims unless `acceptanceMode === "target_distribution"` AND `speculativeSamplingVerified === true`.
- **`validateProbabilityDistribution(dist, opts?)`** *(Python: `validate_probability_distribution(...)`)* — fail-closed validation (non-negative integer token IDs, finite probabilities, sum within `tol` of `1.0`) with order-independent sorted-key renormalization.
- **`computeResidualDistribution(targetProbs, draftProbs, opts?)`** *(Python: `compute_residual_distribution(...)`)* — computes normalized positive residual `max(0, p - q) / sum(max(0, p - q))`; fails closed if positive mass is zero.
- **`sampleFromDistribution(dist, u, opts?)`** *(Python: `sample_from_distribution(...)`)* — deterministic inverse-CDF draw for `u in [0, 1)`.
- **`speculativeRejectionSampleChunk(draftTokenIds, draftProbs, targetProbs, opts?)`** *(Python: `speculative_rejection_sample_chunk(...)`)* — accepts draft token `x` with probability `min(1, p(x) / q(x))`, handles float64 ULP boundary drift (`max_diff <= 1e-12`), samples residual on first rejection, and draws optional bonus token from `targetProbs[k]` when all `k` tokens accept. Supports deterministic `seed` or injected `rng`.
- **`runSpeculativeSamplingDecode(draftDistFn, targetDistFn, promptTokenIds, opts?)`** *(Python: `run_speculative_sampling_decode(...)`)* — multi-step Leviathan decode loop producing a verified `target_distribution` result.

---

## 10. Skew-Gated Selective Hotset Pinning *(v0.2.0)*

Per-layer MoE hotset planner with hard dynamic LRU headroom and canonical SHA-256 tamper verification (`src/serving_policy.mjs` / `mothra.hotset`).

### Constants & Functions
- **`SKEW_GATED_HOTSET_PLAN_SCHEMA`** = `"mothra.skew_gated_hotset_plan.v1"`
- **`DEFAULT_SKEW_GATED_POLICY`** *(Python: `SkewGatedHotsetPolicy`)*:
  - `minGini` / `min_gini`: `0.65`
  - `maxNormalizedEntropy` / `max_normalized_entropy`: `0.80`
  - `minDynamicSlotFraction` / `min_dynamic_slot_fraction`: `0.35`
  - `minDynamicTopKMultiple` / `min_dynamic_topk_multiple`: `2`
  - `minOosHitLiftOverLru` / `min_oos_hit_lift_over_lru`: `0.0`
  - `maxPinFraction` / `max_pin_fraction`: `0.65`
  - `internalFitFraction` / `internal_fit_fraction`: `0.60`
- **`simulateLayerPinnedLru(layerSelections, opts)`** *(Python: `simulate_layer_pinned_lru(...)`)* — exact single-layer simulation of permanently pinned experts + dynamic LRU over `[T][K]` routing selections.
- **`buildSkewGatedHotsetPlan(opts)`** *(Python: `build_skew_gated_hotset_plan(...)`)* — fits strictly on `[0, trainTokenCount)` with internal warm-started chronological `fit -> cal` calibration, enforces `min_dynamic_slots = max(min_dynamic_topk_multiple * top_k, ceil(C * min_dynamic_slot_fraction))`, and attaches self-verifying `plan_sha256` (`canonicalSha256` / `canonical_sha256`).
- **`validateSkewGatedHotsetPlan(plan)`** *(Python: `validate_skew_gated_hotset_plan(plan)`)* — fail-closed validator rejecting any schema mismatch, dynamic headroom breach, gate-rule violation, summary inconsistency, or `plan_sha256` tampering.

---

## 11. Python CLI (`mothra`)

| Subcommand | Description |
| --- | --- |
| `mothra version` | Print installed `mothra` SDK version JSON. |
| `mothra admit` | Run fail-closed native tile VRAM & buffer admission (`exit 0` admitted, `exit 2` blocked). |
| `mothra ca-eval` | Evaluate cellular-automata edge conductance, migration potential, and migration admission. |
| `mothra placement` *(v0.2.0)* | Derive a declarative hardware-bandwidth placement plan JSON (`exit 2` on fail-closed violation). |
| `mothra bench-gate` *(v0.2.0)* | Run bandwidth-ceiling, synthetic-timing, and claim-discipline verification on a trace JSON (`exit 0` pass, `exit 2` fail). |
