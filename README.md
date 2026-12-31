# MUSUBI-X1-Coriolis-A0

**Cryptographically Anchored 32-Lane Parallel Compute SoC — Full Physical Implementation & Tapeout Signoff on SKY130A**

`musubi_x1_coriolis_a0_top` (`p2b4_t5c`) is a `123.87 mm²` hierarchical multi-macro digital SoC designed and closed from RTL through full physical verification on the SkyWater 130 nm (`sky130_fd_sc_hd`) process using an open-source ASIC flow (OpenROAD, Magic, Netgen, KLayout). All signoff gates—3-corner post-fill RCX static timing, static IR drop, Magic/KLayout GDS XOR, Netgen LVS, and full-die unmodified foundry KLayout DRC—closed at **zero violations**.

<p align="center">
  <img src="assets/die_metals_4k.png" alt="MUSUBI-X1-Coriolis-A0 Metal Stack Die Render (4096x2664)" width="100%" />
</p>

> **IP & Verification Notice:** This public repository publishes architecture documentation, title-stamped die/macro renders, and signoff evidence for technical and recruiter review. Fabricable/buildable IP (RTL, GDSII, DEF, ODB, gate-level netlists, SDC) is held privately and cryptographically bound to [`signoff/SHA256SUMS.txt`](signoff/SHA256SUMS.txt). See [`LICENSE`](LICENSE) and [`SECURITY.md`](SECURITY.md).

---

## What Is MUSUBI-X1-Coriolis-A0?

`MUSUBI-X1-Coriolis-A0` is a self-contained **parallel compute and cryptographic-acceleration SoC** that places four 8-lane compute clusters (`32` parallel execution lanes total), `128 KB` of tightly-coupled on-chip SRAM (`8× 16 KB` banks), dual hardware `Keccak-f1600` sponge engines, and a true hardware random number generator (`RO-TRNG-DRBG`) onto a single `13.80 × 8.98 mm` die.

### The Engineering Gap It Fills

Most open-source silicon projects fall into two extremes: tiny single-block student cores (`< 5 mm²`) that never encounter real SoC routing/power/DRC bottlenecks, or proprietary commercial chips whose physical implementation methodology is hidden behind NDAs. `MUSUBI-X1-Coriolis-A0` bridges that gap by:

1. **Co-locating parallel compute with hardware root-of-trust primitives:** Eliminates off-chip bottlenecks for workloads that require both high-throughput vector/lane processing and continuous cryptographic hashing, authentication, or fresh hardware entropy.
2. **Proving large-die hierarchical closure on open-source EDA:** Demonstrates that a `124 mm²`, 47-macro SoC can achieve zero-violation timing, `< 4 mV` IR drop, clean LVS, and unmodified foundry DRC closure on commodity hardware (`8 GB` RAM) through disciplined floorplanning, macro hardening, and coordinate-verified tiled DRC.

### Target Applications

| Domain | How `MUSUBI-X1-Coriolis-A0` Is Used |
| :--- | :--- |
| **Post-Quantum & SHA-3 Acceleration** | Dual `keccak_f1600` macros accelerate SHA-3, SHAKE128/256, and the hash-heavy bottlenecks of NIST PQC schemes (ML-KEM / ML-DSA / SPHINCS+), seeded directly by the on-die `RO-TRNG-DRBG`. |
| **Authenticated Edge Compute & DSP** | `32` parallel compute lanes fed by `128 KB` of local banked SRAM execute data-parallel kernels (filtering, matrix/vector ops, telemetry processing) with inline hardware hashing and key generation. |
| **Hardware Root-of-Trust / Secure Enclave** | Isolated physical entropy generation (`RO-TRNG-DRBG`) paired with hardened cryptographic sponges enables deterministic key derivation, secure boot verification, and attested execution. |
| **Large-Die Open-Silicon Reference** | Serves as a verified physical-design benchmark for hierarchical macro integration, row-segment tap ECO closure, and memory-bounded full-die foundry DRC on SKY130A. |

---

## How the Chip Connects (Subsystem Roles & Dataflow)

The die uses a mirrored **4-quadrant topology** organized around a central vertical crypto/entropy spine and an equatorial bus channel so every compute cluster has balanced wirelength to both local SRAM banks and the central security/control fabric:

- **4× Compute Cluster Macros (Corners — `4.00 × 3.80 mm` each):** Each quadrant houses one hardened cluster containing `8×` compute lane macros (`32` lanes chip-wide). Clusters handle data-parallel execution and interface directly with their adjacent SRAM column.
- **8× 16 KB SRAM Macros (Inner Columns — `1.64 × 1.98 mm` each):** Split symmetrically into West (`4× 16 KB`) and East (`4× 16 KB`) columns (`128 KB` total) right between the clusters and the central spine, minimizing memory-access latency and routing congestion.
- **Central Crypto & Entropy Spine:** Houses `2×` `keccak_f1600` cryptographic permutation engines (`1.06 × 0.98 mm` each) and `1×` `ro_trng_drbg` hardware entropy/DRBG macro (`1.46 × 1.32 mm`), feeding authenticated digests and fresh random seeds onto the central trunk.
- **Equatorial Bus & Top-Level PDN/Clock Trunk:** A dedicated horizontal channel across the die equator bridges the West/East compute-and-memory halves with the central spine, carrying global clock distribution, reset, control fabrics, and low-impedance `met4`/`met5` power stripes.

```mermaid
flowchart LR
    subgraph WEST["West Compute Quadrant"]
        C0["Cluster Macro 0<br/>4.00 x 3.80 mm<br/>(8x Lane Macros)"]
        C2["Cluster Macro 2<br/>4.00 x 3.80 mm<br/>(8x Lane Macros)"]
    end

    subgraph SRAM_W["West SRAM Column (64 KB)"]
        SW["4x 16 KB SRAM<br/>1.64 x 1.98 mm each"]
    end

    subgraph SPINE["Central Spine & Equatorial Trunk"]
        K0["Keccak-f1600 #0<br/>1.06 x 0.98 mm"]
        BUS["Equatorial Bus, Clock<br/>& Top-Level PDN Spine"]
        TRNG["RO-TRNG-DRBG<br/>1.46 x 1.32 mm"]
        K1["Keccak-f1600 #1<br/>1.06 x 0.98 mm"]
    end

    subgraph SRAM_E["East SRAM Column (64 KB)"]
        SE["4x 16 KB SRAM<br/>1.64 x 1.98 mm each"]
    end

    subgraph EAST["East Compute Quadrant"]
        C1["Cluster Macro 1<br/>4.00 x 3.80 mm<br/>(8x Lane Macros)"]
        C3["Cluster Macro 3<br/>4.00 x 3.80 mm<br/>(8x Lane Macros)"]
    end

    WEST <--> SRAM_W <--> SPINE <--> SRAM_E <--> EAST
```

---

## Silicon Specifications

| Parameter | Specification |
| :--- | :--- |
| **Top Cell / Release Tag** | `musubi_x1_coriolis_a0_top` (`p2b4_t5c` / `v1.0-p2b4-t5c`) |
| **Process / Standard Cells** | SkyWater SKY130A (`sky130_fd_sc_hd`, 5-metal stack) |
| **Die Dimensions / Area** | `13.800 mm × 8.976 mm` (`123.87 mm²`) |
| **Compute Hierarchy** | `4×` hardened cluster macros (`4.00 × 3.80 mm`), `32×` lane macros (`0.82 × 0.72 mm`) |
| **On-Chip Memory** | `8×` hardened 16 KB SRAM macros (`128 KB` total, `1.64 × 1.98 mm` each) |
| **Crypto & Entropy Spine** | `2×` `keccak_f1600` (`1.06 × 0.98 mm`), `1×` `ro_trng_drbg` (`1.46 × 1.32 mm`) |
| **Top-Level Netlist** | `36,769` top-level device instances, `36,361` nets (excluding internal macro hierarchy) |
| **Physical Signoff Stack** | OpenROAD (PnR, RCX, STA, VSRC IR), Magic (streamout, extraction), Netgen (LVS), KLayout (streamout, XOR, DRC) |

---

## Tapeout Signoff Scorecard

Extracted directly from the frozen `p2b4_t5c` signoff run ([`signoff/TAPEOUT_SIGNOFF_REPORT.md`](signoff/TAPEOUT_SIGNOFF_REPORT.md), [`signoff/merged_signoff_metrics.json`](signoff/merged_signoff_metrics.json)).

| Signoff Gate | Metric / Corner Scope | Result | Status |
| :--- | :--- | :--- | :---: |
| **Detailed Routing DRC** | OpenROAD DRT | `0` violations | PASS |
| **Antenna Checks** | Violating nets / pins | `0` / `0` | PASS |
| **3-Corner Setup WNS** | `tt` / `ss` / `ff` (post-fill RCX) | `+25.84 ns` / `+10.06 ns` / `+31.73 ns` (`0` viols) | PASS |
| **3-Corner Hold WNS** | `tt` / `ss` / `ff` (post-fill RCX) | `+0.194 ns` / `+0.597 ns` / `+0.050 ns` (`0` viols) | PASS |
| **Max Slew / Max Cap** | `tt` / `ss` / `ff` | `0 / 0 / 0` & `0 / 0 / 0` | PASS |
| **Static IR Drop (VSRC)** | `VPWR` / `VGND` worst-case drop | `3.71 mV` (`0.21%`) / `3.99 mV` (`0.22%`) | PASS |
| **GDSII Equivalence** | Magic vs. KLayout streamout XOR | `0` geometric differences | PASS |
| **Illegal Overlaps** | Magic extraction | `0` | PASS |
| **Netgen LVS** | Top-level schematic vs. layout | `0` errors (`Circuits match uniquely`) | PASS |
| **Full-GDS KLayout DRC** | Unmodified `sky130A_mr.drc` (`deep`), `12/12` tiles | `0` true interior violations | PASS |

---

## Signoff & Verification Flow

```mermaid
flowchart LR
    P0["Phase 0<br/>Floorplan &<br/>Macro Budget"] --> P1["Phase 1<br/>Macro Hardening<br/>(Clusters, SRAM,<br/>Keccak, TRNG)"]
    P1 --> P2["Phase 2<br/>Top-Level PnR,<br/>DRT & Tap ECO"]
    P2 --> STA["3-Corner RCX<br/>STA & VSRC IR<br/>(0 viols, <4 mV)"]
    P2 --> GDS["Dual Streamout<br/>Magic + KLayout<br/>XOR = 0"]
    GDS --> LVS["Magic Ext +<br/>Netgen LVS<br/>(0 errors)"]
    GDS --> DRC["12-Tile Deep DRC<br/>sky130A_mr.drc<br/>(0 interior)"]
    STA --> PKG["Sealed Release<br/>217 MB .tar.zst<br/>+ SHA256SUMS"]
    LVS --> PKG
    DRC --> PKG
```

---

## Physical Layout Gallery (Metal Stack `M1–M5`)

### Hardened Macro Layouts

| Hardened Cluster Macro (`4.00 × 3.80 mm`, 8 Lanes) | Hardened Keccak-f1600 Macro (`1.06 × 0.98 mm`) |
| :---: | :---: |
| <img src="assets/cluster_macro.png" alt="Hardened Cluster Macro" width="100%" /> | <img src="assets/keccak_macro.png" alt="Hardened Keccak-f1600 Macro" width="100%" /> |

| Hardened 16 KB SRAM Macro (`1.64 × 1.98 mm`) | Hardened RO-TRNG-DRBG Macro (`1.46 × 1.32 mm`) |
| :---: | :---: |
| <img src="assets/sram_16kb_macro.png" alt="Hardened 16 KB SRAM Macro" width="100%" /> | <img src="assets/ro_trng_macro.png" alt="Hardened RO-TRNG-DRBG Macro" width="100%" /> |

| Hardened Compute Lane Macro (`0.82 × 0.72 mm`) |
| :---: |
| <img src="assets/lane_macro.png" alt="Hardened Compute Lane Macro" width="60%" /> |

### Full-Layer GDSII Die Render (`4096 × 2664 px`)

<p align="center">
  <img src="assets/die_full_4k.png" alt="MUSUBI-X1-Coriolis-A0 Full-Layer GDSII Render" width="100%" />
</p>

---

## Key Physical Design & Signoff Engineering Notes

1. **Row-Segment Tap ECO for LVS Closure**
   Macro halo fragmentation created isolated standard-cell row segments lacking substrate/well tap ties. A targeted row-segment tap insertion ECO resolved well continuity without disturbing routed signal nets, closing Magic extraction with `0` illegal overlaps and Netgen LVS with `36,769` matched devices and `36,361` matched nets.

2. **Multi-Corner Post-Fill RCX, STA & Static IR Closure**
   Post-fill parasitic extraction and static timing closed cleanly across `nom_tt_025C_1v80`, `nom_ss_100C_1v60`, and `nom_ff_n40C_1v95` with `+10.06 ns` worst-case setup slack (`ss`), `+50 ps` minimum hold slack (`ff`), `0` slew/cap violations, and `< 4 mV` worst-case IR drop (`0.21%` on `VPWR`, `0.22%` on `VGND`).

3. **Full-Die Unmodified `sky130A_mr.drc` Verification Within 8 GB RAM**
   To execute the unmodified SKY130A foundry DRC deck (`feol=1`, `beol=1`, `offgrid=1`, `seal=1`, hierarchical `deep` mode) across `124 mm²` on an 8 GB RAM machine (`5,425 MB` peak tile memory), the filled GDSII was partitioned into a `4 × 3` grid of 12 overlapping tiles (`30 µm` clip halo, `50 µm` outer margin).
   - **Coordinate-Exact Seam Audit ([`signoff/verify_top_coords.log`](signoff/verify_top_coords.log)):** Because KLayout emits cell-local coordinates for boundary-clipped (`$`) subcells, a post-DRC verifier extracted all macro placement transforms (`1,331` cells, `75` macro classes `> 25 µm`) from the full GDSII and transformed every raw marker back into top-level die coordinates:
     - Intact subcell violations: **`0`**
     - Top-cell interior violations: **`0`**
     - Clipped-macro interior violations: **`0`**
     - Boundary-seam artifacts strictly outside each tile's ownership box: `34,396` top-level + `145,880` clipped-macro + `12,845` clipped stdcell (`≤ 25 µm`) = `193,121` total raw items accounted for (`100%`).

---

## Signoff Artifacts & Provenance

| File | Description |
| :--- | :--- |
| [`docs/PHASES.md`](docs/PHASES.md) | Branch-by-branch milestone breakdown & upgrade workflow |
| [`signoff/TAPEOUT_SIGNOFF_REPORT.md`](signoff/TAPEOUT_SIGNOFF_REPORT.md) | Frozen gate-by-gate signoff summary |
| [`signoff/klayout_drc_summary.json`](signoff/klayout_drc_summary.json) | 12-tile DRC breakdown (`unique_violations: 0`) |
| [`signoff/verify_top_coords.log`](signoff/verify_top_coords.log) | Exact top-coordinate transform audit across all 12 `.lyrdb` databases |
| [`signoff/lvs_summary.txt`](signoff/lvs_summary.txt) | Netgen LVS device/net count and unique-match extract |
| [`signoff/merged_signoff_metrics.json`](signoff/merged_signoff_metrics.json) | Aggregated OpenROAD, STA, IR, XOR, and LVS metrics |
| [`signoff/SHA256SUMS.txt`](signoff/SHA256SUMS.txt) | SHA-256 digests binding the private GDSII, views, and `217 MB` `.tar.zst` archive |

---

## Repository Branches

Each engineering milestone is preserved on its own branch (`phase-0-architecture` → `phase-1-macro-hardening` → `phase-2-soc-pnr-eco` → `phase-3-signoff-tapeout` → `main`). See [`docs/PHASES.md`](docs/PHASES.md) for the roadmap and future revision workflow.

## License

Copyright (c) 2026 Aman Kumar. **All Rights Reserved.** See [`LICENSE`](LICENSE) and [`SECURITY.md`](SECURITY.md).
