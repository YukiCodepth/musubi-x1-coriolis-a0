# Implementation Phases & Branch Roadmap

Each implementation stage of `musubi_x1_coriolis_a0` is preserved on its own
Git branch so the full engineering progression is auditable and future silicon
revisions can branch cleanly from `main`.

## Completed Branches (`Rev-A0 / p2b4_t5c`)

| Branch | Milestone Scope | Key Gate Closed |
| :--- | :--- | :--- |
| `phase-0-architecture` | SoC hierarchy definition, 124 mm² floorplan budget, macro inventory, IP boundary | Frozen top-level macro dimensions & quadrant topology |
| `phase-1-macro-hardening` | Bottom-up hardening of compute clusters (4x), lanes (32x), 16 KB SRAMs (8x), Keccak-f1600 (2x), RO-TRNG-DRBG (1x) | Clean macro LEF/LIB/GDS views ready for top-level integration |
| `phase-2-soc-pnr-eco` | Top-level placement, PDN, CTS, detailed routing, antenna repair, and targeted row-segment tap ECO | `0` DRT DRC, `0` antenna violations, substrate/well continuity restored |
| `phase-3-signoff-tapeout` | 3-corner post-fill RCX + STA, VSRC static IR drop, Magic/KLayout GDS XOR, Netgen LVS, 12-tile unmodified KLayout DRC | `0` timing/slew/cap, `<4 mV` IR, `0` XOR, `0` LVS, `0` DRC |
| `main` (`v1.0-p2b4-t5c`) | Frozen tapeout release dossier & SHA-256 provenance bundle | `12/12` release files + `.tar.zst` checksum verified |

## Starting a Future Silicon Upgrade (e.g., `Rev-A1`)

```bash
git checkout main
git checkout -b phase-4-rev-a1
```
