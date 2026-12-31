# Changelog

All notable changes to `cobs_framing` (`Blood-Libs/cobs-framing`) are documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **COBS (`cobs.blood`):** Full parity with `cobs 0.5.1` (Cheshire & Baker 1999):
  - `max_encoding_overhead` and `max_encoding_length` exact bounds.
  - SIMD-accelerated `encode`, `encode_with_sentinel`, `encode_including_sentinels`,
    `decode`, `decode_with_sentinel`, `decode_with_sentinel_report`, `decode_in_place`,
    `decode_in_place_report`, `decode_in_place_with_sentinel`, plus allocating `*_vec` helpers.
  - Zero-allocation streaming `EncoderState`, `CobsEncoder`, `DecoderState`, `CobsDecoder`,
    `CobsFrameIter`, and owned-buffer `CobsDecoderOwned`.
- **COBS/R (`cobsr.blood`):** Reduced-overhead COBS (`encode_r`, `decode_r`,
  `decode_r_in_place`, `decode_r_in_place_report`, `encode_r_vec`, `decode_r_vec`).
- **SLIP (`slip.blood`):** RFC 1055 `slip_encode`, `slip_encode_double_end`, `slip_decode`,
  `slip_decode_in_place`, `slip_decode_in_place_report`, `slip_encode_vec`, `slip_decode_vec`,
  and zero-allocation `SlipFrameIter`.
- **HDLC / PPP (`hdlc.blood`):** RFC 1662 `hdlc_encode`, `hdlc_decode`, table-driven
  CRC-16/X-25 FCS (`hdlc_fcs16`, `hdlc_fcs16_update`, `hdlc_fcs16_verify`),
  `hdlc_encode_with_fcs`, `hdlc_decode_with_fcs`, `*_vec` helpers, and `HdlcFrameIter`.
- **KISS (`kiss.blood`):** Amateur Radio / AX.25 TNC `KissHeader` (4-bit port + 4-bit
  command), `kiss_encode`, `kiss_decode`, `kiss_encode_vec`, `kiss_decode_vec`, and
  `KissFrameIter`.
- **Verification:** Comprehensive unit test suite covering Cheshire & Baker / Wikipedia
  vectors, `cobs 0.5.1` edge cases, COBS/R, SLIP, HDLC+CRC16, KISS,
  `@budget(max_heap_allocs: 0)` proofs across every framing protocol, `std.Tape` property
  tests, and zero-trap fuzzing.
