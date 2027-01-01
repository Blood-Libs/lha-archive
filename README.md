# `lha_archive` — Pure Blood LHA / LZH Archive Codec & `-lh4-`..`-lh7-` Engine

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/lha-archive/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/lha-archive/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/lha-archive@v0.1.0 --name lha_archive`
> **Docs & Benchmarks:** [blood-libs.github.io/lha-archive/](https://blood-libs.github.io/lha-archive/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Compression & Integrity

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.246 ms | 2.899 ms | **Blood 2.33× faster** |
| WASM32 `Oz` gz | 12.5 KiB | 15.8 KiB | -21% |
| Native ELF / RSS | 184.7 KiB / 1900 KiB | 326.8 KiB / 2436 KiB | -43% ELF |
| LLVM Tests | 32/32 passed (1.27s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-dependency LHA / LZH (`.lzh`, `.lha`) archive container codec, pure-Blood `-lh0-`/`-lz4-`/`-pm0-`/`-lhd-`/`-lh4-`/`-lh5-`/`-lh6-`/`-lh7-` decompressor, pure-Blood `-lh5-` LZSS + canonical Huffman compressor, zero-allocation `LhaEntryIter`, and canonical `.lzh` archive writer in pure **Blood `v0.0.26`**, inspired by `royaltm/rust-delharc` (`delharc 0.8.1`).

Supported LHA / LZH features:

- **CRC-16-IBM (`0xA001` reflected) (`crc16.blood`):**
  - Canonical 256-entry `CRC16_TABLE: [u16; 256]` plus a 2 KiB L1-resident slicing-by-4 accelerator (`crc16`, `crc16_update`, `Crc16`).
- **All 4 LHA Header Levels + Extended Headers Zero-Alloc (`header.blood`):**
  - **Level 0:** `header_size`, wrapping mod-256 checksum verification, `method`, sizes, MS-DOS timestamp, attributes, base filename, `file_crc`, and Level 0 extended area (Unix/OS-9/OSK metadata + PMarc/Amiga comments).
  - **Level 1:** `skip_size` adjustment (`compressed_size = skip_size - extra_headers_len`), wrapping sum, OS type, and chained extended headers with `0x00` Header CRC-16 verification.
  - **Level 2:** `u16` total header size (including 1-byte padding and OS-9/68k `-2` length quirks), Unix `u32` timestamp, OS type, chained extended headers, and `0x00` Header CRC-16 verification.
  - **Level 3:** `word_size == 4` signature check, `u32` total header size, `u32`-sized chained extended headers, and `0x00` Header CRC-16 verification.
  - **Extended Headers:** `0x00` Common Header CRC-16, `0x01` Filename, `0x02` Directory (`0xFF` -> `/`), `0x3F` Comment, `0x40` MS-DOS Attributes, `0x41` Windows FILETIME, `0x42` 64-bit File Sizes, `0x50` Unix Permissions, `0x51` Unix UID/GID, `0x52` Unix Group, `0x53` Unix Owner, `0x54` Unix Timestamp, `0x71` MorphOS Metadata Comment, and `0x7F` Level 3 Extended Attributes.
  - **`LhaEntryIter` (`@derive(Copy)`):** zero-allocation iterator over `[u8]` proven with `@budget(max_heap_allocs: 0)` (supports SFX offset via `LhaEntryIter.at_offset`).
  - **Path sanitization:** 100% parity with `delharc::LhaHeader::parse_pathname_to_str()` (strips `.`, `..`, leading/repeated separators; escapes control & non-ASCII bytes to `%xx`; zero-alloc `parse_pathname_into`).
- **Pure-Blood LHA Decompression & Compression (`huffman.blood`, `lzss.blood`):**
  - **`-lh0-` / `-lz4-` / `-pm0-` (Stored):** zero-copy `extract_stored_slice` and zero-alloc `extract_stored_into` with strict `file_crc` verification.
  - **`-lhd-` (Directory):** zero-byte directory metadata (plus Amiga `-lh0-` empty directory quirk).
  - **`-lh4-` (4 KiB), `-lh5-` (8 KiB), `-lh6-` (32 KiB), `-lh7-` (64 KiB) Decoder:** MSB-first 64-bit `BitReader`, 12-bit primary lookup table (`CT`) + 8-bit LUTs (`PT`/`OT`) + compact binary-tree fallback supporting arbitrary code lengths up to 255, direct `SpareWriter` SIMD LZ77 match copy with pre-start space (`0x20`) history handling, strict `file_crc` check, and anti-zip-bomb `LhaLimits`.
  - **Reusable `LhaDecoder`:** extracts multi-file archives into a reusable `Vec<u8>` buffer with **0 heap allocations** per file (proven with `@budget(max_heap_allocs: 0)`).
  - **`-lh5-` Compressor (`encode_lh5` / `encode_lh5_into`):** 8 KiB LZSS 3-byte hash-chain match finder + length-limited canonical Huffman block encoder (`16,384` commands/block).
- **Canonical `.lzh` Writer (`writer.blood`):**
  - `LhaWriter` writes Level 0, Level 1, and Level 2 archives with `-lh0-`, `-lh5-`, and `-lhd-` entries, Extended Headers (`0x00` Header CRC-16, `0x01`, `0x02`, `0x3F`, `0x40`, `0x50`, `0x54`), automatic Level 2 low-byte-zero padding, and `0x00` archive terminator — 100% readable by upstream `delharc 0.8.1`.

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only) — runs identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero lint findings:** passes `blood check` and `blood lint` with `0` findings and zero lint suppressions (`LhaEntry` fits in 64 bytes `@derive(Copy)`).
- **Verified against real historical archives:** tested bit-for-bit against Amiga LHA 1.22 (`level0`/`1`/`2`, `-lh4-`), OS/2 LHA 2.08 (Level 3), ExpLZH 7.23 (`-lh5-`/`-lh6-`/`-lh7-`, Windows FILETIME), MorphOS LHA 2.717, and Unix LHA 1.14i.

## Installation

Add `lha_archive` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "lha_archive", git: "https://github.com/Blood-Libs/lha-archive", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Iterating & Extracting an `.lzh` Archive (Zero Per-File Allocation)

```blood
let it: lha_archive.LhaEntryIter = lha_archive.LhaEntryIter.new()
let dec: lha_archive.LhaDecoder = lha_archive.LhaDecoder.new()
let limits: lha_archive.LhaLimits = lha_archive.LhaLimits.default()
let out: Vec<u8> = Vec.with_capacity_u8(65_536u64)

loop {
    let .Some(entry) = it.next(archive_bytes)? else { break }
    let path: str = entry.parse_pathname(archive_bytes)
    out.clear()
    let n: u64 = dec.extract_entry_into(archive_bytes, entry, limits, mut out)?
    let _ = (path, n, entry.file_crc)
}
```

### Writing a Canonical `.lzh` Archive (Level 2 `-lh5-` + `-lh0-` + `-lhd-`)

```blood
let w: lha_archive.LhaWriter = lha_archive.LhaWriter.new(.Level2, .Lh5)
w.add_directory("docs")?
w.add_file("docs/readme.txt", std.bytes.of_str("Pure Blood LHA codec!\n").view_of())?
w.set_method(.Lh0)
w.add_file("raw/data.bin", raw_bytes)?
let lzh_bytes: Vec<u8> = w.finish()
```

### Zero-Allocation Scanning (`@budget(max_heap_allocs: 0)`)

```blood
let it: lha_archive.LhaEntryIter = lha_archive.LhaEntryIter.new()
let name_buf: [u8; 256] = [0u8; 256]
let .Some(entry) = it.next(archive_bytes)? else { return }
let nlen: u64 = entry.parse_pathname_into(archive_bytes, mut name_buf)?
let stored_bytes: [u8] = lha_archive.extract_stored_slice(archive_bytes, entry)?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `LhaError`, `LhaLimits`, `CompressionMethod`, `OsType`, MS-DOS/FILETIME helpers, extended header constants |
| `crc16.blood` | `CRC16_TABLE: [u16; 256]`, slicing-by-4 `crc16` / `crc16_update`, stateful `Crc16` |
| `header.blood` | Zero-alloc Level 0/1/2/3 header parser, `LhaEntry` (64B `Copy`), `LhaEntryIter`, `ExtraHeaderIter`, path/comment/Unix/Windows metadata |
| `huffman.blood` | MSB-first 64-bit `BitReader`, 12-bit/8-bit LUT + binary-tree fallback `HuffTable`, `BitWriter`, length-limited canonical code builder |
| `lzss.blood` | Stored `-lh0-`/`-lz4-`/`-pm0-` zero-copy/zero-alloc extractors, reusable `LhaDecoder` (`-lh4-`..`-lh7-`), and `-lh5-` LZSS + Huffman encoder |
| `writer.blood` | Canonical `.lzh` `LhaWriter` (Header Levels 0/1/2, `-lh0-`, `-lh5-`, `-lhd-`, Extended Headers + Header CRC-16) |

## Parity vs Upstream (`delharc 0.8.1`)

| Feature | `delharc 0.8.1` | `lha_archive 0.1.0` | Notes |
|---|---|---|---|
| Header Levels 0, 1, 2, 3 + Extended Headers | Yes | Yes | Zero-alloc `LhaEntryIter` (`@budget(max_heap_allocs: 0)`) |
| CRC-16-IBM (`0xA001`) Header & File Verification | Yes (1B/iter) | Yes (slicing-by-4) | L1-resident 2 KiB table |
| `-lh0-`, `-lz4-`, `-pm0-`, `-lhd-` | Read | Read + Write (`-lh0-`/`-lhd-`) | Zero-copy slice path |
| `-lh4-` (4 KiB), `-lh5-` (8 KiB) | Read | Read + Write (`-lh5-`) | 12-bit LUT + fallback tree + `SpareWriter` |
| `-lh6-` (32 KiB), `-lh7-` (64 KiB) | Read | Read | Bit-exact verified against ExpLZH 7.23 fixtures |
| Pathname Normalization & Security Stripping | Yes | Yes | Bit-exact parity with `parse_pathname_to_str()` |
| `.lzh` Archive Writer (`Level 0/1/2`) | No | Yes | 100% readable by `delharc 0.8.1` |
| `-lh1-`, `-lhx-`, `-lzs-`, `-lz5-`, `-pm1-`, `-pm2-` | Optional features | Planned (Phase 2) | Header parsed; extraction cleanly returns `.UnsupportedMethod` |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `delharc` 0.8.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`7545235240414033207`), ABBA interleaving, and `5×` liveness gates. Full harness and all 220 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 220-lha-archive Benchmark Workload (LHA / LZH Archive Levels 0/1/2 + `-lh5-` / `-lh0-` / `-lhd-`)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.246 ms/call | 2.899 ms/call | **Blood 2.33× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1900 KiB | 2436 KiB | -22% |
| **Native ELF binary** (stripped release) | 184.7 KiB | 326.8 KiB | -43% |
| **Release build time** (cold) | 3.1s | 5.8s | 1.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.378 ms/call | 3.940 ms/call | **Blood 2.86× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 47.9 KiB / **18.5 KiB** | 44.5 KiB / 16.4 KiB | +13% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 23.0 KiB / **12.5 KiB** | 34.1 KiB / 15.8 KiB | -21% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (1.27s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.33× faster natively** (`1.246 ms` vs `2.899 ms`) and **Blood is 2.86× faster in WASM32** (-21% `Oz` gz), with `0 unsafe`, `caps: []`, -43% native ELF, and -22% Peak RSS.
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

## License & Credits

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
Inspired by `royaltm/rust-delharc` (`delharc`, MIT OR Apache-2.0) and the LHA/LZH archive format specification.
