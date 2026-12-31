# NOTICE

`cobs_framing` (`Blood-Libs/cobs-framing`) is an independent, clean-room pure Blood
implementation of embedded serial packet framing protocols: **COBS** (Consistent Overhead
Byte Stuffing, Cheshire & Baker 1999), **COBS/R** (Reduced COBS, Cheshire / Fortier),
**SLIP** (RFC 1055), **HDLC / PPP** asynchronous byte-stuffing with CRC-16/X-25 FCS
(RFC 1662), and **KISS** (Amateur Radio / AX.25 TNC framing).

## Upstream Reference Studied

- **Project:** `jamesmunns/cobs.rs` (crate `cobs` `0.5.1`)
  - **Repository:** <https://github.com/jamesmunns/cobs.rs>
  - **Crates.io `cobs 0.5.1` VCS SHA (`.cargo_vcs_info.json`):** `dd983bf63e9a28826b7b17a568ff9c831e4863b1`
  - **Upstream Git `HEAD` inspected:** `2c2738cda1cb149a796f077785b5928a3afbd97e`
  - **Original Authors / Copyright:** Allen Welkie, James Munns, Robin Mueller, and `cobs.rs` contributors
  - **Original License:** `MIT OR Apache-2.0`

## Specifications Implemented

- **COBS (Consistent Overhead Byte Stuffing):** Stuart Cheshire & Mary Baker,
  *"Consistent Overhead Byte Stuffing"*, IEEE/ACM Transactions on Networking, Vol. 7, No. 2,
  April 1999 (pp. 159–172). Includes full parity with `cobs 0.5.1` (`max_encoding_overhead`,
  `max_encoding_length`, `encode`, `encode_with_sentinel`, `encode_including_sentinels`,
  `decode`, `decode_with_sentinel`, `decode_in_place`, `decode_in_place_report`,
  `decode_in_place_with_sentinel`, streaming `EncoderState` / `CobsEncoder` /
  `DecoderState` / `CobsDecoder` / `CobsDecoderOwned`, and `CobsFrameIter`).
- **COBS/R (COBS Reduced):** Craig McQueen / Jacques Fortier / Stuart Cheshire reduced-overhead
  COBS extension folding the final payload octet into the final code byte whenever
  `last_byte >= code`.
- **SLIP (Serial Line Internet Protocol):** J. Romkey, IETF RFC 1055 (June 1988) — standard
  and double-END noise-flushing framing (`END=0xC0`, `ESC=0xDB`, `ESC_END=0xDC`,
  `ESC_ESC=0xDD`).
- **HDLC / PPP Asynchronous Framing:** W. Simpson, IETF RFC 1662 (July 1994) — flag
  delimitation (`0x7E`), escape octet (`0x7D`), complement mask (`0x20`), and 16-bit
  CRC-16/X-25 FCS (`0x8408` reflected polynomial, `0xFFFF` init/final XOR, `0xF0B8` good
  verification residue).
- **KISS (Keep It Simple, Stupid TNC Protocol):** Mike Chepponis (K3MC) & Phil Karn (KA9Q),
  ARRL 6th Computer Networking Conference (1987) — `FEND=0xC0`, `FESC=0xDB`, `TFEND=0xDC`,
  `TFESC=0xDD`, 4-bit port nibble and 4-bit command nibble framing.

## Upstream Compatibility Notes (`cobs 0.5.1`)

- `cobs 0.5.1` implements byte-by-byte `EncoderState` / `DecoderState` loops and supports
  `#![no_std]` via `default-features = false` (pulling `heapless 0.9` and `thiserror 2`).
- `cobs_framing` uses Blood's portable SIMD `std.bytes.find_byte` / `std.bytes.find_byte2`,
  SIMD `std.slice.copy_bytes`, and single-pass fused `std.simd.u8x32` XOR codecs to deliver
  zero-allocation (`@budget(max_heap_allocs: 0)`), bit-for-bit interoperable COBS framing
  plus COBS/R, SLIP, HDLC+FCS, and KISS in a single zero-dependency (`caps: []`, `0 unsafe`)
  freestanding package.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
