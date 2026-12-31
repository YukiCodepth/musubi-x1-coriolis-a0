# MUSUBI-X1-Coriolis-A0
**124 mm² 32-Lane Parallel Compute & Crypto SoC · SKY130A Signoff (`p2b4_t5c`)**

Zero-violation physical signoff on `sky130_fd_sc_hd` (OpenROAD, Magic, Netgen, KLayout).  
`RTL / GDS / DEF / ODB` withheld privately · Provenance anchored in [`signoff/SHA256SUMS.txt`](signoff/SHA256SUMS.txt) · [`LICENSE`](LICENSE) · [`SECURITY.md`](SECURITY.md)

<p align="center">
  <img src="assets/die_metals_4k.png" alt="Metal Stack Die Render" width="100%" />
</p>

## TL;DR
- **What:** 32-lane parallel compute SoC + 128 KB SRAM + dual Keccak-f1600 + RO-TRNG-DRBG on `13.80 × 8.98 mm`.
- **Gap filled:** Bridges tiny `<5 mm²` student cores and NDA-locked dies with real multi-macro PDN, ECO, LVS, and 12-tile DRC closure on 8 GB RAM.
- **Proof:** Signed SSH commits, title-stamped renders, `SHA-256` digests (`11d8813ac89f...` archive), zero public source leakage.

## Applications
| Use Case | Role of `MUSUBI-X1-Coriolis-A0` |
| :--- | :--- |
| **Post-Quantum / SHA-3** | Dual `keccak_f1600` engines + `RO-TRNG-DRBG` seeding |
| **Edge DSP / Compute** | 32 lanes + 128 KB banked SRAM for local kernels |
| **Root of Trust** | Hardware entropy + sponge digests + attested boot |
| **PD Reference** | 47-macro SKY130A floorplan, tap ECO & tiled DRC |

## Chip Topology & Links
| Block | Size / Count | Linked To |
| :--- | :--- | :--- |
| **Compute Clusters** | 4× (`4.00 × 3.80 mm`, 8 lanes each) | Adjacent West/East SRAM column |
| **SRAM Banks** | 8× 16 KB (`1.64 × 1.98 mm`, 128 KB) | Sits between clusters & central spine |
| **Crypto / Entropy** | 2× Keccak (`1.06 × 0.98`), 1× TRNG (`1.46 × 1.32`) | Central spine & equatorial bus |
| **Spine / PDN** | M1–M5 trunk + equatorial bus | Bridges W/E halves, clocks, resets, power |

```mermaid
flowchart LR
    W["West Clusters<br/>C0, C2 (16 lanes)"] <--> SW["West SRAM<br/>64 KB"] <--> SP["Central Spine<br/>2x Keccak + TRNG<br/>+ Eq. Bus"] <--> SE["East SRAM<br/>64 KB"] <--> E["East Clusters<br/>C1, C3 (16 lanes)"]
```

## Specs
| Metric | Value |
| :--- | :--- |
| **Top / Tag** | `musubi_x1_coriolis_a0_top` · `v1.0-p2b4-t5c` |
| **PDK / Area** | SKY130A (`sky130_fd_sc_hd`) · `123.87 mm²` |
| **Netlist** | `36,769` instances · `36,361` nets |
| **Tools** | OpenROAD · Magic · Netgen · KLayout |

## Signoff Scorecard
| Gate | Scope | Result |
| :--- | :--- | :--- |
| **DRT / Antenna** | OpenROAD | `0` DRC · `0/0` antenna |
| **Setup WNS** | `tt` / `ss` / `ff` (RCX) | `+25.84` / `+10.06` / `+31.73 ns` |
| **Hold WNS** | `tt` / `ss` / `ff` (RCX) | `+0.194` / `+0.597` / `+0.050 ns` |
| **Slew / Cap** | `tt` / `ss` / `ff` | `0` viols |
| **Static IR** | `VPWR` / `VGND` | `3.71 mV` (`0.21%`) / `3.99 mV` (`0.22%`) |
| **XOR / Overlaps** | Magic vs KLayout / Ext | `0` / `0` |
| **LVS** | Netgen | `0` errors (unique match) |
| **Full DRC** | `sky130A_mr.drc` (12 tiles) | `0` interior viols |

## Layout Gallery (`M1–M5`)
| Cluster (`4.00×3.80 mm`) | Keccak-f1600 (`1.06×0.98 mm`) |
| :---: | :---: |
| <img src="assets/cluster_macro.png" width="100%" /> | <img src="assets/keccak_macro.png" width="100%" /> |

| SRAM 16 KB (`1.64×1.98 mm`) | RO-TRNG-DRBG (`1.46×1.32 mm`) |
| :---: | :---: |
| <img src="assets/sram_16kb_macro.png" width="100%" /> | <img src="assets/ro_trng_macro.png" width="100%" /> |

| Lane (`0.82×0.72 mm`) | Full GDSII (`4096×2664`) |
| :---: | :---: |
| <img src="assets/lane_macro.png" width="100%" /> | <img src="assets/die_full_4k.png" width="100%" /> |

## Engineering Highlights
- **Row-segment tap ECO:** Fixed isolated halo rows → `0` overlaps, `36,769` LVS devices matched.
- **3-corner RCX + IR:** Closed `tt`/`ss`/`ff` (`+10.06 ns` min setup, `+50 ps` min hold, `<4 mV` IR).
- **12-tile DRC audit:** `4×3` grid (`30 µm` halo, `5,425 MB` peak) + transform check → `0` interior viols (`193,121` raw markers mapped).

## Artifacts & Branches
- **Proof:** [`TAPEOUT_SIGNOFF_REPORT.md`](signoff/TAPEOUT_SIGNOFF_REPORT.md) · [`klayout_drc_summary.json`](signoff/klayout_drc_summary.json) · [`verify_top_coords.log`](signoff/verify_top_coords.log) · [`lvs_summary.txt`](signoff/lvs_summary.txt) · [`merged_signoff_metrics.json`](signoff/merged_signoff_metrics.json) · [`SHA256SUMS.txt`](signoff/SHA256SUMS.txt)
- **Branches:** `phase-0-architecture` → `phase-1-macro-hardening` → `phase-2-soc-pnr-eco` → `phase-3-signoff-tapeout` → `main` ([`docs/PHASES.md`](docs/PHASES.md))
