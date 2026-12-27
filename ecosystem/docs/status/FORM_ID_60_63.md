# Wave form-id-60-63: the Form ID moves to bits 60–63

Date: 2026-12-27. Branch: `claude/project-thread-y6z3cq`.
Decision: [SHD-CCP D1](https://github.com/BioChainAI/SHD-CCP/tree/main/decisions/D1-form-id-position), option A,
2026-12-12. This wave applies it here.

## What changed

Wire format `einstein-tile/2` replaces `einstein-tile/1`. It is `SHDCCP-EINSTEIN-2` in SHD-CCP-core.

| Field | einstein-tile/1 | einstein-tile/2 |
|---|---|---|
| form_id | 40–43 | **60–63** |
| cycle_step | 61–63 | 57–59 |
| wheel_idx | 58–60 | 54–56 |
| struct_sel | 56–57 | 52–53 |
| gate_byte | 48–55 | 44–51 |
| step_mux | 44–47 | 40–43 |
| stream_slot, scale_reg, payload | 36–39, 32–35, 0–31 | unchanged |

- `geometric_labs.tile_codec`, the profile document, the vector generator, the master suite's own packer, the
  geometric clock, the AlexNetH sidecar's wire id and the Research IDE's Cosmo-ID packer.
- Two vector files: the sixteen tiles, and the 12-layer Merkle fixture, because its root hashes tiles. The other three are
  byte-identical.
- The compatibility gate reads `shdccp_einstein_v2.json` and requires `SHDCCP-EINSTEIN-2`. It refuses
  `einstein-tile/1`.
- The lock points at the matching commits of SHD-CCP-core, Kernel-Registry, PolyShard-Agent and Polycentric-Orchestrator.

## Compatibility rationale

- Field widths, field order and payload semantics are the same, so every stored tile converts without loss with
  `tile_codec.upgrade_v1`. The conversion permutes bits; a test checks all 64.
- The bits cannot show which format wrote a word. Readers must be told, and old tiles stay readable in an envelope as
  Carrier Kind 8, `EINSTEIN1_TILES`.
- The South Halo is no longer the top byte. Filters read `(tile >> 52) & 0xff`; `tile >> 52` gives Form and halo.
- Hashes over tiles change: a Merkle root made from `einstein-tile/1` words is only reproduced from those words.

## Frozen files

These files were frozen at Wave 00. `docs/status/sanctioned-changes.v1.json` records the new hash of each one with this
reason, and the preservation gate accepts exactly those bytes. `preservation.v1.json` is not regenerated.

## Not changed

Papers, dated checkpoints and wave evidence, including `verification/reference/original_master_suite.py`, keep the
published layout (Fifteen Lemmas §6.1, Table 4). The Research IDE still checks papers against that table; its guide says
so.
