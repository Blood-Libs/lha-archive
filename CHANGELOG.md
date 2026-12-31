# Changelog

## v0.1.0 — Initial Release

- Implemented pure-Blood (`caps: []`, `0 unsafe`, zero external dependencies) LHA / LZH archive container codec and compression engine (`lha_archive`).
- Added canonical CRC-16-IBM (`0xA001` reflected) with 256-entry `CRC16_TABLE` and 2 KiB slicing-by-4 accelerator (`crc16.blood`).
- Added zero-allocation parser for all 4 LHA header levels (Level 0, 1, 2, 3), chained Extended Headers (`0x00`, `0x01`, `0x02`, `0x3F`, `0x40`, `0x41`, `0x42`, `0x50..0x54`, `0x71`, `0x7F`), `LhaEntryIter`, `ExtraHeaderIter`, and `delharc`-compatible pathname/comment normalization (`header.blood`).
- Added MSB-first 64-bit `BitReader`, 12-bit/8-bit LUT + compact binary-tree fallback canonical `HuffTable`, `BitWriter`, and length-limited canonical Huffman code builder (`huffman.blood`).
- Added pure-Blood decoders for `-lh0-`, `-lz4-`, `-pm0-`, `-lhd-`, `-lh4-`, `-lh5-`, `-lh6-`, and `-lh7-` with reusable `LhaDecoder` and direct `SpareWriter` output, plus pure-Blood `-lh5-` LZSS hash-chain + canonical Huffman block compressor (`lzss.blood`).
- Added canonical `.lzh` `LhaWriter` emitting Level 0, Level 1, and Level 2 archives with `-lh0-`, `-lh5-`, `-lhd-`, Extended Headers, and Header CRC-16 (`writer.blood`).
- Verified with 32 BIR VM tests (`failed=0, refused=0`), real historical upstream test vectors (Amiga LHA 1.22, OS/2 LHA 2.08 Level 3, ExpLZH 7.23 `-lh5-`/`-lh6-`/`-lh7-`, MorphOS LHA 2.717, Unix LHA 1.14i), `@budget(max_heap_allocs: 0)` proofs, `std.Tape` property tests, zero-trap fuzzing, and `0 lint findings`.
