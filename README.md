# `cobs_framing` — Pure Blood Zero-Alloc COBS, COBS/R, SLIP, HDLC/PPP & KISS Framing Suite

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/cobs-framing/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/cobs-framing/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/cobs-framing@v0.1.0 --name cobs_framing`
> **Docs & Benchmarks:** [blood-libs.github.io/cobs-framing/](https://blood-libs.github.io/cobs-framing/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.920 ms | 1.187 ms | **Blood 1.29× faster** |
| WASM32 `Oz` gz | 3.7 KiB | 8.3 KiB | -56% |
| Native ELF / RSS | 149.8 KiB / 1904 KiB | 302.0 KiB / 2416 KiB | -50% ELF |
| LLVM Tests | 50/50 passed (0.83s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, SIMD-accelerated, zero-allocation embedded serial packet framing library in pure
**Blood `v0.0.26`**, providing **100% wire parity with `cobs 0.5.1`** (`jamesmunns/cobs.rs`)
plus the complete family of classic serial byte-stuffing protocols (**COBS/R**, **SLIP**,
**HDLC/PPP + CRC-16/X-25**, and **KISS**).

## Protocol Coverage

- **COBS (`cobs.blood`, Cheshire & Baker 1999 — 100% parity with `cobs 0.5.1`):**
  - Exact size helpers: `max_encoding_overhead`, `max_encoding_length`.
  - SIMD block codec: `encode`, `encode_with_sentinel`, `encode_including_sentinels`,
    `decode`, `decode_with_sentinel`, `decode_with_sentinel_report`, `decode_in_place`,
    `decode_in_place_report`, `decode_in_place_with_sentinel`, plus allocating `*_vec` helpers.
  - Uses portable SIMD `std.bytes.find_byte`, SIMD 2×32B `std.slice.copy_bytes`, and
    single-pass fused `std.simd.u8x32` XOR block copy when `sentinel != 0x00`.
  - Incremental zero-allocation streaming: `EncoderState`, `CobsEncoder`, `DecoderState`,
    `CobsDecoder`, `CobsDecoderOwned`, and `CobsFrameIter`.
- **COBS/R (`cobsr.blood`, Reduced COBS — Cheshire / Fortier):**
  - `encode_r`, `decode_r`, `decode_r_in_place`, `decode_r_in_place_report`, `encode_r_vec`,
    `decode_r_vec` — folds the final payload byte into the final code byte whenever
    `last_byte >= code`, saving 1 byte per packet (down to 0-byte overhead).
- **SLIP (`slip.blood`, RFC 1055):**
  - `slip_encode`, `slip_encode_double_end`, `slip_decode`, `slip_decode_in_place`,
    `slip_decode_in_place_report`, `slip_encode_vec`, `slip_decode_vec`, and `SlipFrameIter`
    (`END=0xC0`, `ESC=0xDB`, `ESC_END=0xDC`, `ESC_ESC=0xDD`).
- **HDLC / PPP (`hdlc.blood`, RFC 1662):**
  - `hdlc_encode`, `hdlc_decode`, table-driven CRC-16/X-25 FCS (`0x8408` reflected poly,
    `0xFFFF` init/final XOR, `0xF0B8` good check residue), `hdlc_encode_with_fcs`,
    `hdlc_decode_with_fcs` (streaming 2-byte rolling window, zero extra scratch space),
    `*_vec` helpers, and `HdlcFrameIter` (`FLAG=0x7E`, `ESC=0x7D`, `XOR=0x20`).
- **KISS (`kiss.blood`, Amateur Radio / AX.25 TNC):**
  - `KissHeader` (4-bit TNC port + 4-bit command nibble, properly escaping `0xC0`/`0xDB`
    header bytes), `kiss_encode`, `kiss_decode`, `kiss_encode_vec`, `kiss_decode_vec`, and
    `KissFrameIter` (`FEND=0xC0`, `FESC=0xDB`, `TFEND=0xDC`, `TFESC=0xDD`).

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only) — compiles identically to native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero-allocation (`@budget(max_heap_allocs: 0)`):** Every slice-based encoder,
  decoder, in-place decoder, streaming state machine, and frame iterator is verified with
  `@budget(max_heap_allocs: 0)` in the test suite.

## Installation

Add `cobs_framing` to your `package.blood`:

```blood
Package {
    name: "my_serial_link"
    src: "."
    deps: [
        Dep { name: "cobs_framing", git: "https://github.com/Blood-Libs/cobs-framing", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc COBS Encode / Decode

```blood
let payload: [u8; 4] = [0x11u8, 0x22u8, 0x00u8, 0x33u8]
let enc: [u8; 16] = [0u8; 16]
let dec: [u8; 16] = [0u8; 16]

let enc_len: u64 = cobs_framing.encode(payload, mut enc)?
let rep: cobs_framing.DecodeReport = cobs_framing.decode(enc[0u64..enc_len], mut dec)?
assert rep.frame_size() == 4u64
assert std.bytes.eq(dec[0u64..rep.frame_size], payload)
```

### Zero-Alloc HDLC Frame with CRC-16/X-25 FCS

```blood
let msg: [u8] = "telemetry-packet"
let wire: [u8; 64] = [0u8; 64]
let out: [u8; 32] = [0u8; 32]

let wlen: u64 = cobs_framing.hdlc_encode_with_fcs(msg, mut wire)?
let rep: cobs_framing.DecodeReport = cobs_framing.hdlc_decode_with_fcs(wire[0u64..wlen], mut out)?
assert std.bytes.eq(out[0u64..rep.frame_size], msg)
```

### Iterating Concatenated Serial Frames

```blood
let it: cobs_framing.CobsFrameIter = cobs_framing.CobsFrameIter.new(rx_buffer)
let frame_buf: [u8; 256] = [0u8; 256]
loop {
    let .Some(n) = it.next_decoded(mut frame_buf)? else { break }
    let _ = frame_buf[0u64..n]
}
```

## Parity & Coverage vs Upstream (`cobs 0.5.1`)

| Feature / Area | `cobs_framing` `v0.1.0` | Upstream `cobs 0.5.1` | Notes |
|---|---|---|---|
| `max_encoding_overhead` / `max_encoding_length` | Complete | Complete | Exact bit-for-bit parity (`0 -> 1`, `ceil(n/254)`) |
| `encode` / `encode_including_sentinels` / `encode_with_sentinel` | Complete (SIMD `find_byte` + `copy_bytes` + fused SIMD XOR) | Complete (byte-by-byte `EncoderState`) | `encode` returns `fails { FramingError }` instead of panicking |
| `decode` / `decode_with_sentinel` / `decode_in_place` / `decode_in_place_report` | Complete (SIMD block decode + `DecodeReport`) | Complete (byte-by-byte `DecoderState` + `DecodeReport`) | `decode_with_sentinel` works on exact-size `dst` buffers without trailing garbage hazard |
| Streaming `EncoderState`, `CobsEncoder`, `DecoderState`, `CobsDecoder`, `CobsDecoderOwned` | Complete (`@derive(Copy)` zero-alloc + owned variant) | Complete (`CobsDecoder<'a>`, `CobsDecoderHeapless<N>`, `CobsDecoderOwned`) | `CobsEncoder`/`CobsDecoder` take `mut dst: [u8]` per call (no lifetimes, `Copy`) |
| `CobsFrameIter` over concatenated streams | Complete (`0x00` & custom sentinel) | Not included | Zero-alloc SIMD sentinel scanner |
| COBS/R (`encode_r`, `decode_r`, `decode_r_in_place`) | Complete | Not included | Saves 1 byte when `last_byte >= code` |
| SLIP (RFC 1055) + `SlipFrameIter` | Complete | Not included | Standard & double-END framing + in-place decode |
| HDLC / PPP (RFC 1662) + CRC-16/X-25 FCS + `HdlcFrameIter` | Complete | Not included | `0x8408` table + `0xF0B8` good check, 0-scratch FCS strip |
| KISS (AX.25 TNC) + `KissFrameIter` | Complete | Not included | 4-bit port/command nibbles, escapes `0xC0`/`0xDB` headers |
| Zero-Alloc Proofs (`@budget(max_heap_allocs: 0)`) | Proven across all 5 protocols | `#![no_std]` supported (`default-features = false`) | Zero heap allocations verified by Blood BIR VM |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Supported (`caps: []`, `0` deps) | Supported (`default-features = false`) | Both compile freestanding with 0 host imports |

## Known Limitations

- `cobs_framing` `v0.1.0` operates strictly on in-memory slices and buffers (`caps: []`);
  UART/TTY/serial port I/O and async transport drivers are intentionally outside the pure
  framing layer.
- HDLC / PPP implements the standard RFC 1662 16-bit CRC-16/X-25 FCS (`0x8408`) and
  default `0x7E`/`0x7D` escape set; optional PPP Async-Control-Character-Map (ACCM) escaping
  of arbitrary `< 0x20` control bytes and 32-bit FCS-32 are not included in `v0.1.0`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `cobs` 0.5.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`10027224859871429373`), ABBA interleaving, and `5×` liveness gates. Full harness and all 246 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 246-cobs-framing Benchmark Workload (COBS Serial Packet Framing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.920 ms/call | 1.187 ms/call | **Blood 1.29× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1904 KiB | 2416 KiB | -21% |
| **Native ELF binary** (stripped release) | 149.8 KiB | 302.0 KiB | -50% |
| **Release build time** (cold) | 2.0s | 3.7s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.010 ms/call | 1.391 ms/call | **Blood 1.38× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 11.8 KiB / **4.3 KiB** | 21.7 KiB / 9.0 KiB | -52% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 8.2 KiB / **3.7 KiB** | 18.0 KiB / 8.3 KiB | -56% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=50 executed=50 passed=50 failed=0 skipped=0 refused=0` (0.83s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.29× faster natively** (`0.920 ms` vs `1.187 ms`) and **Blood is 1.38× faster in WASM32** (-56% `Oz` gz), with `0 unsafe`, `caps: []`, -50% native ELF, and -21% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
Upstream attribution (`jamesmunns/cobs.rs` `cobs 0.5.1`) and protocol references are
documented in [`NOTICE.md`](NOTICE.md).
