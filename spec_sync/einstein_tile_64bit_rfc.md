# Einstein Tile reference profile, wire format einstein-tile/2

Status: local implementation profile derived from the attached blueprint and
Python runner, pending the canonical Layer 0 RFC. This is not an upstream spec
snapshot or a claim of cross-language conformance.

All wire words are unsigned 64-bit integers, serialized big-endian. Header:

| Bits | Field | Width |
|---|---|---|
| 60–63 | form_id | 4 |
| 57–59 | cycle_step | 3 |
| 54–56 | wheel_idx (index, not wheel residue) | 3 |
| 52–53 | struct_sel | 2 |
| 44–51 | gate_byte | 8 |
| 40–43 | step_mux | 4 |
| 36–39 | stream_slot | 4 |
| 32–35 | scale_reg | 4 |
| 0–31 | payload | 32 |

The South Halo is bits 52–59, an eight-bit routing label, never an authenticator.
`tile >> 52` gives the Form ID and the South Halo together.

Stream IDs combine `(struct_sel << 4) | stream_slot`.
Out-of-range values raise ValueError rather than silently masking.

## Change from einstein-tile/1

Until 2026-12-27 this profile put `form_id` at bits 40–43 and the fields above it
four bits higher. [SHD-CCP decision D1](https://github.com/BioChainAI/SHD-CCP/tree/main/decisions/D1-form-id-position)
fixed the Form ID at bits 60–63 for every BioChain tile. Field widths, field
order and payload semantics did not change, so the fixture profile keeps its
name; only the wire format is new. The fields are those of `SHDCCP-EINSTEIN-2`
in SHD-CCP-core. The bits cannot show which format wrote them: a stream must
declare `einstein-tile/1` or `einstein-tile/2`, and `tile_codec.upgrade_v1`
converts the older one without loss. The Fifteen Lemmas monograph (§6.1,
Table 4) and the original master suite print the einstein-tile/1 layout and are
kept as published.

## Payload forms

* Form 0: opaque uint32; semantics not specified in the supplied artifacts.
* Form 1: doubled Hurwitz coordinates in bytes dw, dx, dy, dz, most significant
  first. The runner masks dw to seven bits, so this profile requires 0 <= dw <=
  127 and -127 <= dx,dy,dz <= 127, with uniform parity. Bit 31 and coordinate
  -128 are reserved. Negative scalar inputs are rejected, never silently
  changed to another quaternion. The original runner's negative-scalar mask is
  lossy; its hash example is retained only as a historical reference fixture.
* Form 2: x1 at bits 20–29, x2 at 10–19, x3 at 0–9. Top two payload bits zero.
  Residues must be canonical for (881,883,887). This packing is a documented
  local choice: the attachments give widths but no complete Form-2 wire layout.
* Form 3: raw IEEE-754 binary32 bits, network byte order. Generic payload access
  preserves all NaN bit patterns; Python float conversion need not do so.
* Forms 4–15: opaque uint32, round-trippable, pending Codex shape schemas.
  Encoding/decoding these envelopes does not validate a shape.

## Golden vectors

Run `make vectors`; use `make check-vectors` to detect drift without writing.
JSON uses exact decimal integers; wire tiles are fixed-width hex strings to
avoid JavaScript's 53-bit integer limit. Other arbitrary-width integer fields
must likewise be parsed with a bigint-capable reader. Rational rectangle bounds
are strings `numerator/denominator` (integers may appear without `/1`). JSON
ordering and indentation are fixed; no timestamps or random unseeded data occur.
The package multiplication table uses doubled coordinates; S5 addresses use
ordinary coordinates and are explicitly labeled.

Canonical associates use lexicographic minimum over the 24 LEFT unit associates.
This local convention awaits the absent Proposition 4.3 text. The tile codec
does not implicitly canonicalize: normalization can change stream orientation.
