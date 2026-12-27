# Changelog: CR-0001

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow [../../VERSIONING.md](../../VERSIONING.md).

## [Unreleased]

### Changed
- Frame profile `cr-0001.otp-frame.v0.1`: the base tile profile moved to wire format `einstein-tile/2`, which puts
  `form_id` at bits 60–63 (SHD-CCP decision D1). The nine tiles carry the same fields; the vectors were regenerated and
  `v0` frames do not decode. Open question Q1 is answered.

## [0.1.0] - 2026-10-19

### Added
- Clean-room classical Lamport baseline in the challenge style, with a pluggable hash. It is checked against the upstream README values.
- Track E1: an exact Hurwitz/Lipschitz norm-5 walk and its factorization preimage attack, kept as a negative control.
- Track E3: the frame profile `cr-0001.otp-frame.v0`, made of nine tiles (a Form-2 CRT index and eight Form-0 fragments), with a strict `FrameVerifier`.
- Golden vectors `vectors/cr0001_v0.json` and a generator with `--check`.
- Research documents 00–04, references and a runnable demo.
