# Wave twelve-default-layouts: naming the tile's layout

Date: 2026-12-28. Branch: `claude/project-thread-advp20`.
Source: SHD-CCP's [twelve default kernel layouts](https://github.com/BioChainAI/SHD-CCP/blob/main/SHD-CCP_Kernel_Ontology/00_Ontology_Core/default_layouts.md).

## What changed

- `einstein-tile/2` (`SHDCCP-EINSTEIN-2`) is layout 1 of the twelve.
- `einstein-tile/1` (`SHDCCP-EINSTEIN-1`) is the legacy layout, number 13. It is kept for reference and never written.
- The wording says so in `README.md`, `docs/PROTOCOL_COMPATIBILITY.md` and the note in
  `contracts/protocol_profiles.v1.json`.

## Compatibility rationale

No bits, vectors, wire ids or JSON keys change. `tile_codec.upgrade_v1` stays, so old tiles can still be converted. The
lock keeps its commits, because the matching upstream changes are documentation only.

## New data

The set is closed. New data uses the default layout whose fields fit it and a new Carrier Kind, not a new layout. A
relation between two tiles is a style link (layout 12), which leaves both tiles and their hashes as they are.

## Follow-up, 2027-01-01

`docs/resources/BioChainAI_Architecture.md` section 3 still showed the legacy layout as the current one. It now shows
layout 1. Documentation only: no code, vectors or wire ids change.

## Not changed

Frozen files, papers, dated checkpoints and wave evidence. Papers keep the published layout (Fifteen Lemmas §6.1,
Table 4), which is the legacy layout.
