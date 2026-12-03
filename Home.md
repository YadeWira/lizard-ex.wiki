# lizard-ex

`lizard-ex` is the maintenance line of [Lizard](https://github.com/inikep/lizard), the compressor
with very fast decompression. The code base is Lizard 2.1, with its API, its block and frame
formats and its compression levels unchanged: a stream written here decodes with Lizard 2.1, and
since 2.2.2 the compressed output is byte-identical release to release. It is lossless.

```sh
lizard -29 file        # -> file.liz
lizard -d file.liz     # -> file
```

| Case | Ratio | Compression | Decompression |
|---|---|---|---|
| `-10`, fastLZ4 | 2.050 | 445 MB/s | 2560 MB/s |
| `-20`, LIZv1 | 2.187 | 326 MB/s | 1758 MB/s |
| `-40`, LIZv1 + Huffman | 2.622 | 240 MB/s | 1049 MB/s |
| `-49`, LIZv1 + Huffman | 3.490 | 1.9 MB/s | 1084 MB/s |

Numbers: lizard-ex 2.3.0, `silesia.tar` (212 MB), one core of an Intel Xeon E5-2697A v4 at
2.60 GHz, gcc 14.2, best of three. Full table: [Benchmarks](Benchmarks).

## What it guarantees

- **Every stream any version of this line wrote still decodes**, and a stream written here decodes
  with Lizard 2.1. The block format, the frame format, the API and the levels are unchanged.
- **The output is byte-identical release to release** since 2.2.2. 32-bit and 64-bit builds can
  differ at six levels, by design; every stream decodes everywhere.
- **Damaged input is rejected, not trusted.** The decoders return an error instead of reading out
  of bounds; the frame checksum (XXH32, on by default) detects corruption.

## Pages

- [Installing](Installing) — release archives, verification, quarantine on macOS
- [Using lizard](Using-lizard) — every flag, pipes, file safety, exit status
- [Compression levels](Compression-levels) — the four methods and what to pick
- [Compatibility and format](Compatibility-and-format) — what "drop-in" means, limits, the promise
- [Benchmarks](Benchmarks) — measured ratio and speed, and what was measured and rejected
- [Safety and robustness](Safety-and-robustness) — fuzzing, sanitizers, corrupt input, what it does not do
- [Library API](Library-API) — block, frame, streaming and dictionary calls
- [Platforms](Platforms) — supported systems, and what CI runs on each
- [Building](Building) — Linux, macOS, Windows with mingw-w64, flags and reproducibility
- [Testing](Testing) — the suites, the fuzzers and what counts as passed
- [Source layout](Source-layout) — what each file and folder does
- [Releases](Releases) — version history and whether the format changed
- [FAQ](FAQ) — the usual questions, and where to report a bug

Optional pages: [History](History) (the upstream text and the author's 2025 note),
[Findings](Findings) (experiments that were measured and rejected),
[Author benchmarks 2025](Author-Benchmarks-2025) and [Maintenance](Maintenance).

## The c-ex family

`lizard-ex` follows the c-ex standard for README, wiki and command line contract, shared with
[bcm-ex](https://github.com/YadeWira/bcm-ex),
[heatshrink-ex](https://github.com/YadeWira/heatshrink-ex),
[lzfse-ex](https://github.com/YadeWira/lzfse-ex),
[lz5-ex](https://github.com/YadeWira/lz5-ex),
[lzham-ex](https://github.com/YadeWira/lzham-ex),
[ultra-fast-lzma2](https://github.com/YadeWira/ultra-fast-lzma2) and
[FreeArc-ex](https://github.com/YadeWira/FreeArc-ex).

## Releases

Binaries for Linux (x86_64, i386, arm64), Windows (x64, x86) and macOS (arm64) are attached to each
[release](https://github.com/YadeWira/lizard-ex/releases), with `SHA256SUMS`. They are reproducible
from the tag; the Windows ones are built with mingw-w64, and Visual Studio is not supported since
2.3.0.
