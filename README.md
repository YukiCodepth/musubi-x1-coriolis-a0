# MUSUBI-X1-Coriolis-A0

**Hierarchical 124 mm² SoC Physical Implementation & Tapeout Signoff on SKY130A**

`musubi_x1_coriolis_a0_top` (`p2b4_t5c`) is a multi-macro digital SoC taken from hierarchical floorplanning through full physical signoff on SkyWater 130 nm (`sky130_fd_sc_hd`) using OpenROAD, Magic, Netgen, and KLayout. All signoff gates—3-corner post-fill RCX static timing, VSRC static IR drop, Magic vs. KLayout GDS XOR, Netgen LVS, and full-die unmodified foundry KLayout DRC—closed at **zero violations**.

<p align="center">
  <img src="assets/die_metals_4k.png" alt="MUSUBI-X1-Coriolis-A0 Metal Stack Die Render (4096x2664)" width="100%" />
</p>

> **IP & Verification Notice:** This public repository publishes signoff evidence, renders, and architecture documentation for recruiter and technical review. Fabricable/buildable IP (RTL, GDSII, DEF, ODB, netlists, SDC) is held privately and cryptographically bound to [`signoff/SHA256SUMS.txt`](signoff/SHA256SUMS.txt). See [`LICENSE`](LICENSE) and [`SECURITY.md`](SECURITY.md).

---

## Silicon Specifications

| Parameter | Specification |
| :--- | :--- |
| **Top Cell / Release Tag** | `musubi_x1_coriolis_a0_top` (`p2b4_t5c` / `v1.0-p2b4-t5c`) |
| **Process / Standard Cells** | SkyWater SKY130A (`sky130_fd_sc_hd`, 5-metal stack) |
| **Die Dimensions / Area** | `13.800 mm × 8.976 mm` (`123.87 mm²`) |
| **Compute Hierarchy** | `4×` hardened cluster macros (`4.00 × 3.80 mm`), `32×` lane macros (`0.82 × 0.72 mm`) |
| **On-Chip Memory** | `8×` hardened 16 KB SRAM macros (`1.64 × 1.98 mm`) in twin columns flanking the central spine |
| **Crypto & Entropy Spine** | `2×` `keccak_f1600` macros (`1.06 × 0.98 mm`), `1×` `ro_trng_drbg` (`1.46 × 1.32 mm`) |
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

## Floorplan & Interconnect Architecture

The chip uses a symmetric 4-quadrant floorplan with a central vertical interconnect spine and an equatorial bus channel distributing clocks, resets, and high-fanout buses across the four compute clusters, twin SRAM columns, and crypto/TRNG engines.

```mermaid
flowchart LR
    subgraph WEST["West Compute Quadrant"]
        C0["Cluster Macro 0<br/>4.00 x 3.80 mm<br/>(8x Lane Macros)"]
        C2["Cluster Macro 2<br/>4.00 x 3.80 mm<br/>(8x Lane Macros)"]
    end

    subgraph SRAM_W["West SRAM Column"]
        SW["4x 16 KB SRAM<br/>1.64 x 1.98 mm each"]
    end

    subgraph SPINE["Central Spine & Equatorial Trunk"]
        K0["Keccak-f1600 #0<br/>1.06 x 0.98 mm"]
        BUS["Equatorial Bus, Clock<br/>& Top-Level PDN Spine"]
        TRNG["RO-TRNG-DRBG<br/>1.46 x 1.32 mm"]
        K1["Keccak-f1600 #1<br/>1.06 x 0.98 mm"]
    end

    subgraph SRAM_E["East SRAM Column"]
        SE["4x 16 KB SRAM<br/>1.64 x 1.98 mm each"]
    end

    subgraph EAST["East Compute Quadrant"]
        C1["Cluster Macro 1<br/>4.00 x 3.80 mm<br/>(8x Lane Macros)"]
        C3["Cluster Macro 3<br/>4.00 x 3.80 mm<br/>(8x Lane Macros)"]
    end

    WEST <--> SRAM_W <--> SPINE <--> SRAM_E <--> EAST
```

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

## Physical Layout Gallery

### Full-Layer GDSII Die Render (`4096 × 2664 px`)

<p align="center">
  <img src="assets/die_full_4k.png" alt="MUSUBI-X1-Coriolis-A0 Full-Layer GDSII Render" width="100%" />
</p>

### Hardened Macro Layouts

| Hardened Cluster Macro (4.00 x 3.80 mm, 8 Lanes) | Hardened Keccak-f1600 Macro (1.06 x 0.98 mm) |
| :---: | :---: |
| <img src="assets/cluster_macro.png" alt="Hardened Cluster Macro (4.00 x 3.80 mm, 8 Lanes)" width="100%" /> | <img src="assets/keccak_macro.png" alt="Hardened Keccak-f1600 Macro (1.06 x 0.98 mm)" width="100%" /> |

| Hardened 16 KB SRAM Macro (1.64 x 1.98 mm) | Hardened RO-TRNG-DRBG Macro (1.46 x 1.32 mm) |
| :---: | :---: |
| <img src="assets/sram_16kb_macro.png" alt="Hardened 16 KB SRAM Macro (1.64 x 1.98 mm)" width="100%" /> | <img src="assets/ro_trng_macro.png" alt="Hardened RO-TRNG-DRBG Macro (1.46 x 1.32 mm)" width="100%" /> |

| Hardened Compute Lane Macro (0.82 x 0.72 mm) |
| :---: |
| <img src="assets/lane_macro.png" alt="Hardened Compute Lane Macro (0.82 x 0.72 mm)" width="65%" /> |


---

## Key Physical Design & Signoff Engineering Notes

1. **Row-Segment Tap ECO for LVS Closure**
   Macro halo fragmentation created isolated standard-cell row segments lacking substrate/well tap ties. A targeted row-segment tap insertion ECO resolved well continuity without disturbing routed signal nets, closing Magic extraction with `0` illegal overlaps and Netgen LVS with `36,769` matched devices and `36,361` matched nets.

2. **Multi-Corner Post-Fill RCX, STA & Static IR Closure**
   Post-fill parasitic extraction and static timing closed cleanly across `nom_tt_025C_1v80`, `nom_ss_100C_1v60`, and `nom_ff_n40C_1v95` with `+10.06 ns` worst-case setup slack (`ss`), `+50 ps` minimum hold slack (`ff`), `0` slew/cap violations, and `<4 mV` worst-case IR drop (`0.21%` on `VPWR`, `0.22%` on `VGND`).

3. **Full-Die Unmodified `sky130A_mr.drc` Verification Within 8 GB RAM**
   To execute the unmodified SKY130A foundry DRC deck (`feol=1`, `beol=1`, `offgrid=1`, `seal=1`, hierarchical `deep` mode) across `124 mm²` on an 8 GB RAM machine (`5,425 MB` peak tile memory), the filled GDSII was partitioned into a `4 × 3` grid of 12 overlapping tiles (`30 µm` clip halo, `50 µm` outer margin).
   - **Coordinate-Exact Seam Audit ([`signoff/verify_top_coords.log`](signoff/verify_top_coords.log)):** Because KLayout emits cell-local coordinates for boundary-clipped (`$`) subcells, a post-DRC verifier extracted all macro placement transforms (`1,331` cells, `75` macro classes `>25 µm`) from the full GDSII and transformed every raw marker back into top-level die coordinates:
     - Intact subcell violations: **`0`**
     - Top-cell interior violations: **`0`**
     - Clipped-macro interior violations: **`0`**
     - Boundary-seam artifacts strictly outside each tile's ownership box: `34,396` top-level + `145,880` clipped-macro + `12,845` clipped stdcell (`≤25 µm`) = `193,121` total raw items accounted for (`100%`).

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

This repository preserves each engineering milestone on a dedicated branch (`phase-0-architecture` → `phase-1-macro-hardening` → `phase-2-soc-pnr-eco` → `phase-3-signoff-tapeout` → `main`). See [`docs/PHASES.md`](docs/PHASES.md) for details.

## License

Copyright (c) 2026 Aman Kumar. **All Rights Reserved.** See [`LICENSE`](LICENSE) and [`SECURITY.md`](SECURITY.md).
