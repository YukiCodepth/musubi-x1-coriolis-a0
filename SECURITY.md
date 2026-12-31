# IP Boundary, Provenance & Security Policy

## Public vs. Private Artifact Separation

This repository intentionally separates verifiable physical signoff proof from
reproducible silicon IP:

- **Published publicly:** Architecture diagrams, title-stamped 4K die and macro
  renders, sanitized timing/IR/LVS/DRC signoff reports, and SHA-256 checksums.
- **Retained privately:** RTL source, GDSII (`musubi_x1_coriolis_a0_top.klayout.gds`
  and `.gds`), routed DEF, OpenROAD ODB, post-layout netlists (`.nl.v`, `.pnl.v`),
  SDC constraints, and build recipes.

## Cryptographic Ownership Proof

All private tapeout deliverables are bound to the SHA-256 digests published in
`signoff/SHA256SUMS.txt`, including the sealed release archive:

- `musubi_x1_coriolis_a0_p2b4_t5c_tapeout.tar.zst` (217 MB):
  `11d8813ac89f4e767232c73f5c84030771c0f499a5119edee22a150456d42d91`

Every commit and release tag in this repository is signed with the author's
Ed25519 SSH signing key.

## Controlled Review for Recruiters & Faculty

Hiring managers, ASIC engineers, or academic reviewers who want to inspect RTL,
timing paths, or live KLayout GDSII during an interview can request a live
walkthrough via the author's GitHub profile.
