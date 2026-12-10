# MoThRA Verified MoE Routing, Transition-Reuse & Skew-Gated Pinning Benchmarks

This report summarizes verified held-out routing, cache-policy, and transition-reuse measurements across three Mixture-of-Experts (MoE) architectures spanning **64 to 384 experts per layer**. Every measurement enforces strict chronological train/validation splitting (zero held-out leakage), compares against both **Unpinned LRU** and the offline **Belady OPT** upper bound, and reports honest read amplification and negative controls.

---

## 1. Evaluated MoE Models & Observed Routing Skew

| Model | Routed Geometry | Active Ratio | Trace Split (Train / Val Tokens) | Mean Layer Gini | Mean Normalized Entropy | Distinct Pairs Used |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| **OLMoE-1B-7B** | `16L x 64E`, Top-8 | `12.50%` | `2,048 / 2,048` (`4,096` total) | `0.345` | `0.949` | `100.0%` (`1,024 / 1,024`) |
| **Qwen3.6-35B-A3B** | `40L x 256E`, Top-8 | `3.13%` | `512 / 512` (`1,024` total) | `0.785` | `0.748` | `75.6%` (`7,741 / 10,240`) |
| **384-Expert Top-8 MoE (60L x 384E)** *(combined)* | `60L x 384E`, Top-8 | `2.08%` | `319 / 319` (`638` total) | `0.900` | `0.623` | `51.7%` (`11,902 / 23,040`) |
| **384-Expert Top-8 MoE (60L x 384E)** *(long-context)* | `60L x 384E`, Top-8 | `2.08%` | `255 / 256` (`511` total) | `0.911` | `0.608` | `46.5%` (`10,711 / 23,040`) |

**Key structural finding:** Routing skew increases dramatically with total expert count. `OLMoE-1B-7B` (`64E`) is nearly uniform (`Gini = 0.345`, `Entropy = 0.949`), whereas `Qwen3.6-35B-A3B` (`256E`, `Gini = 0.785`) and `384-Expert Top-8 MoE (60L x 384E)` (`Gini = 0.900–0.911`) concentrate routing heavily onto hot subsets — meaning no single static pinning rule fits all MoE models.

---

## 2. Held-Out Cache Policy & Transition-Reuse Sweep

All policies below were fit exclusively on `[0, train_token_count)` and evaluated on strictly held-out `[train_token_count, T)` tokens under identical per-layer slot budgets `C`.

- **Unpinned LRU:** Standard per-layer dynamic LRU cache of `C` slots.
- **Skew-Gated Pin + LRU (`mothra.skew_gated_hotset_plan.v1`):** Pins a layer only when (1) hard dynamic LRU headroom `>= max(2 * top_k, ceil(0.35 * C))`, (2) `gini >= 0.65` or `normalized_entropy <= 0.80`, and (3) internal chronological calibration (`60% fit / 40% cal`, warm-started) beats unpinned LRU.
- **Skew-Gated Pin + Transition Prefetch:** Combines skew-gated pinning with bounded transition-reuse prefetching.
- **Belady OPT:** Clairvoyant offline upper bound (impossible online, included to measure remaining gap).

### 2.1 OLMoE-1B-7B (`16L x 64E`, Top-8, `2,048` Held-Out Validation Tokens)

| Slot Ratio (`C / E`) | Gated-On Layers (Pins) | Unpinned LRU | Skew-Gated Pin | Combined + Prefetch | Prefetch Precision / Read Amp | Belady OPT | OPT Gap Closed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `50.0%` (`C = 32`) | `0 / 16` (`0`) | `74.21%` | `74.21%` (`+0.00 pp`) | **`79.15%` (`+4.94 pp`)** | `79.9%` / `1.168x` | `89.12%` | **`33.1%`** |
| `66.7%` (`C = 43`) | `0 / 16` (`0`) | `87.35%` | `87.35%` (`+0.00 pp`) | **`88.99%` (`+1.64 pp`)** | `84.7%` / `1.141x` | `95.43%` | **`20.3%`** |
| `80.0%` (`C = 51`) | `0 / 16` (`0`) | `94.61%` | `94.61%` (`+0.00 pp`) | **`95.00%` (`+0.39 pp`)** | `86.9%` / `1.110x` | `98.20%` | **`10.9%`** |

- Because `OLMoE-1B-7B` routing is near-uniform (`Gini = 0.345`), skew-gated pinning automatically disables itself on **`16 / 16` layers** — guaranteeing **zero pinning regression** (`+0.00 pp`) while transition-reuse prefetch closes up to **`33.1%`** of the gap to Belady OPT.

### 2.2 Qwen3.6-35B-A3B (`40L x 256E`, Top-8, `512` Held-Out Validation Tokens)

| Slot Ratio (`C / E`) | Gated-On Layers (Pins) | Unpinned LRU | Skew-Gated Pin | Combined + Prefetch | Prefetch Precision / Read Amp | Belady OPT | OPT Gap Closed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `25.0%` (`C = 64`) | `36 / 40` (`1,457`) | `82.38%` | **`84.64%` (`+2.27 pp`)** | **`85.92%` (`+3.54 pp`)** | `74.3%` / **`0.920x`** | `91.64%` | **`38.2%`** |
| `40.0%` (`C = 102`) | `35 / 40` (`2,188`) | `91.54%` | **`92.21%` (`+0.67 pp`)** | **`92.66%` (`+1.12 pp`)** | `80.2%` / **`0.963x`** | `96.19%` | **`24.1%`** |
| `50.0%` (`C = 128`) | `31 / 40` (`2,295`) | `94.88%` | **`95.18%` (`+0.30 pp`)** | **`95.40%` (`+0.52 pp`)** | `81.2%` / **`0.976x`** | `97.74%` | **`18.1%`** |

- On `Qwen3.6-35B-A3B`, skew-gated pinning lifts held-out hit rate by **`+2.27 pp`** at `25%` budget, and combining pinning with transition prefetch lifts hit rate by **`+3.54 pp`** (closing **`38.2%`** of the gap to Belady OPT) while **reducing** total fetch traffic below unpinned LRU (`0.920x` read amplification).

### 2.3 384-Expert Top-8 MoE (`60L x 384E`, Top-8)

#### Combined Multi-Domain Trace (`319` Train / `319` Held-Out Validation Tokens)

| Slot Ratio (`C / E`) | Gated-On Layers (Pins) | Unpinned LRU | Skew-Gated Pin | Combined + Prefetch | Prefetch Precision / Read Amp | Belady OPT | OPT Gap Closed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `6.25%` (`C = 24`) | `58 / 60` (`405`) | `76.74%` | **`77.38%` (`+0.64 pp`)** | **`78.64%` (`+1.90 pp`)** | `73.2%` / `1.006x` | `86.84%` | **`18.8%`** |
| `25.0%` (`C = 96`) | `51 / 60` (`2,461`) | `95.47%` | `95.30%` (`-0.16 pp`) | `95.34%` (`-0.13 pp`) | `59.6%` / `1.055x` | `97.44%` | `-6.5%` |
| `33.3%` (`C = 128`) | `38 / 60` (`2,512`) | `97.30%` | `97.22%` (`-0.08 pp`) | `97.24%` (`-0.07 pp`) | `46.5%` / `1.042x` | `98.18%` | `-7.5%` |
| `50.0%` (`C = 192`) | `2 / 60` (`248`) | `98.73%` | `98.73%` (`+0.00 pp`) | `98.73%` (`+0.00 pp`) | `0.0%` / `1.005x` | `98.87%` | `-0.5%` |

#### Long-Context Single-Prompt Trace (`255` Train / `256` Held-Out Validation Tokens)

| Slot Ratio (`C / E`) | Gated-On Layers (Pins) | Unpinned LRU | Skew-Gated Pin | Combined + Prefetch | Prefetch Precision / Read Amp | Belady OPT | OPT Gap Closed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `6.25%` (`C = 24`) | `56 / 60` (`403`) | `77.26%` | **`77.88%` (`+0.63 pp`)** | **`79.02%` (`+1.76 pp`)** | `75.6%` / `1.001x` | `87.05%` | **`18.0%`** |
| `25.0%` (`C = 96`) | `37 / 60` (`1,486`) | `95.52%` | `95.50%` (`-0.03 pp`) | **`95.55%` (`+0.02 pp`)** | `73.6%` / `1.014x` | `97.44%` | `1.1%` |
| `33.3%` (`C = 128`) | `20 / 60` (`1,265`) | `97.40%` | `97.39%` (`-0.01 pp`) | `97.39%` (`-0.01 pp`) | `57.9%` / `1.011x` | `98.19%` | `-1.5%` |
| `50.0%` (`C = 192`) | `0 / 60` (`0`) | `98.53%` | `98.53%` (`+0.00 pp`) | `98.53%` (`+0.00 pp`) | `0.0%` / `1.001x` | `98.56%` | `0.0%` |

---

## 3. Why Hard Dynamic LRU Headroom Is Mandatory (Negative Control)

A critical empirical lesson from tight-VRAM MoE serving (`384-Expert Top-8 MoE (60L x 384E)` at `C = 24` slots per layer on an `8 GiB` consumer GPU):

| Strategy at `C = 24` (`top_k = 8`) | Pinned Slots | Dynamic LRU Slots | Held-Out Outcome |
| --- | ---: | ---: | --- |
| **Naive Over-Pinning** (`16 / 24` static pins) | `16` (`66.7%`) | `8` (`1.0 x top_k`) | **Regresses:** `-0.75 pp` VRAM hit rate (`73.48% -> 72.73%`), `0.974x` wall speedup (dynamic-window thrashing) |
| **MoThRA Skew-Gated Pinning** (hard headroom floor) | `<= 8` (`<= 33.3%`) | **`>= 16` (`2.0 x top_k`)** | **Improves:** `+0.63` to `+0.64 pp` pin-only, **`+1.76` to `+1.90 pp`** with transition prefetch (`~1.00x` read amp) |

Leaving only `1 * top_k` dynamic slots forces every cold expert access to thrash the active token's own dynamic working set. MoThRA v0.2.0 therefore enforces the hard invariant:

```text
min_dynamic_slots = max(min_dynamic_topk_multiple * top_k, ceil(C * min_dynamic_slot_fraction))
```

with defaults `min_dynamic_topk_multiple = 2` and `min_dynamic_slot_fraction = 0.35`, verified fail-closed in both `@tsotchkecorp/mothra` (`validateSkewGatedHotsetPlan`) and Python `mothra` (`validate_skew_gated_hotset_plan`).

---

## 4. Working-Set Oversize Ratios (Per-Layer LRU Target Hit Thresholds)

From measured routing coverage curves across the three models:

| Model | Full Expert Footprint | Per-Layer LRU Budget for `>= 89.7%` Hit | Per-Layer LRU Budget for `>= 94.9%` Hit |
| --- | ---: | --- | --- |
| **OLMoE-1B-7B** (`16L x 64E`) | `12.0 GiB` | `70.3%` (`45 / 64` experts, `1.42x` oversize) | `81.3%` (`52 / 64` experts, `1.23x` oversize) |
| **Qwen3.6-35B-A3B** (`40L x 256E`) | `60.0 GiB` | `37.5%` (`96 / 256` experts, `2.67x` oversize) | — |
| **384-Expert Top-8 MoE (60L x 384E)** | `531.6 GiB` | `16.9%` (`65 / 384` experts, **`5.91x` oversize**) | `33.9%` (`130 / 384` experts, **`2.95x` oversize**) |

Higher expert counts yield higher feasible oversize ratios: at `384` experts per layer, keeping just `16.9%` of experts resident per layer (`5.91x` oversize) achieves `89.8%` demand hit rate, and keeping `33.9%` (`2.95x` oversize) achieves `94.9%` hit rate.
