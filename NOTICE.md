# NOTICE

`lha_archive` (`Blood-Libs/lha-archive`) is an independent, clean-room pure Blood
implementation of the LHA / LZH archive container format (Header Levels 0, 1, 2, and 3
with Extended Headers), pure-Blood `-lh0-`/`-lz4-`/`-pm0-`/`-lhd-`/`-lh4-`/`-lh5-`/
`-lh6-`/`-lh7-` decompression, pure-Blood `-lh5-` LZSS + canonical Huffman compression,
zero-allocation `LhaEntryIter`, and canonical `.lzh` archive writer.

## Upstream Reference Studied

- **Project:** `royaltm/rust-delharc` (crate `delharc` `0.8.1`, MIT OR Apache-2.0)
  - **Repository:** <https://github.com/royaltm/rust-delharc>
  - **Commit SHA studied:** `1421ecb28e45f332a7e56871a58d7d735cb2f5dc` (and crates.io release `v0.8.1`)
  - **Original Author:** Rafał Michalski (`royaltm75@gmail.com`)
  - **Original License:** Dual-licensed under MIT OR Apache-2.0

## Specifications Implemented

- **LHA / LZH Archive Format:**
  - Header Levels 0, 1, 2, and 3 (`header_size`, wrapping mod-256 checksum, `skip_size`,
    `u16`/`u32` total header sizes, Level 2 1-byte padding and OS-9/68k length quirks,
    and `0x00` archive terminator)
  - Extended Headers: `0x00` Common Header CRC-16, `0x01` Filename, `0x02` Directory
    (`0xFF`-separated), `0x3F` Comment, `0x40` MS-DOS Attributes, `0x41` Windows FILETIME,
    `0x42` 64-bit File Sizes, `0x50..0x54` Unix Permissions/UID/GID/Group/Owner/Timestamp,
    `0x71` MorphOS Metadata Comment, and `0x7F` Level 3 Extended Attributes
  - CRC-16-IBM (ARC / reflected polynomial `0xA001`, init `0x0000`, xorout `0x0000`)
- **LHA v2 Compression Codecs:**
  - Stored (`-lh0-`, `-lz4-`, `-pm0-`) and Directory (`-lhd-`)
  - LHarc v2 block-coded LZSS + canonical Huffman (`-lh4-` 4 KiB, `-lh5-` 8 KiB,
    `-lh6-` 32 KiB, `-lh7-` 64 KiB) with MSB-first bitstream, dynamic `PT`/`CT`/`OT`
    trees, and space-initialized (`0x20`) sliding history window

This repository contains no Rust source code copied verbatim from upstream; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under
the Apache License, Version 2.0 (see `LICENSE`). The historical `.lzh` interoperability
vectors in `vectors_tests.blood` are public test fixtures from the MIT/Apache-2.0 upstream
repository used strictly for compatibility verification.
