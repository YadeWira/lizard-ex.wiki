# Benchmarks

All numbers below were measured with **lizard-ex 2.3.0** on a single core of an
**Intel Xeon E5-2697A v4 at 2.60 GHz**, Ubuntu 24.04, **gcc 14.2**, on `silesia.tar`
(211,957,760 bytes). LZ4 is 1.10.0 and zstd is 1.5.7. Each tool ran its own in-memory benchmark
(`-b<level> -i2`); best of three runs, same host and same file for every row.

## How it was measured

- One thread, warm cache, the tool's in-memory benchmark, so the file read and the output write are
  not counted in either tool.
- Compression and decompression speeds are the tool's own report; ratio is original size divided
  by compressed size.
- lizard-ex 2.3.0 was used because 2.3.2's compressed output is byte-identical to 2.3.0's (the
  2.3.1 and 2.3.2 releases were decoder fixes), so the speeds are the same within noise.

| Compressor | Level | Size | Ratio (x) | Compression | Decompression |
|---|---|---|---|---|---|
| **lizard-ex** | `-10` | 103.4 MB | 2.050 | 445 MB/s | 2560 MB/s |
| **lizard-ex** | `-12` | 86.2 MB | 2.458 | 117 MB/s | 2458 MB/s |
| **lizard-ex** | `-16` | 79.4 MB | 2.671 | 42.8 MB/s | 2458 MB/s |
| **lizard-ex** | `-19` | 77.4 MB | 2.738 | 4.1 MB/s | 2413 MB/s |
| **lizard-ex** | `-20` | 96.9 MB | 2.187 | 326 MB/s | 1758 MB/s |
| **lizard-ex** | `-26` | 72.5 MB | 2.925 | 6.4 MB/s | 1529 MB/s |
| **lizard-ex** | `-30` | 85.8 MB | 2.471 | 329 MB/s | 1137 MB/s |
| **lizard-ex** | `-40` | 80.8 MB | 2.622 | 240 MB/s | 1049 MB/s |
| **lizard-ex** | `-49` | 60.7 MB | 3.490 | 1.9 MB/s | 1084 MB/s |
| lz4 | `-1` | 100.9 MB | 2.101 | 530 MB/s | 3314 MB/s |
| lz4 | `-3` | 81.3 MB | 2.606 | 77.0 MB/s | 3172 MB/s |
| lz4 | `-9` | 77.9 MB | 2.721 | 28.9 MB/s | 3182 MB/s |
| lz4 | `-12` | 77.3 MB | 2.743 | 9.7 MB/s | 2931 MB/s |
| zstd | `-1` | 73.3 MB | 2.892 | 1057 MB/s | 947 MB/s |
| zstd | `-3` | 66.3 MB | 3.198 | 530 MB/s | 702 MB/s |
| zstd | `-9` | 59.2 MB | 3.581 | 176 MB/s | 528 MB/s |
| zstd | `-19` | 52.9 MB | 4.010 | 7.9 MB/s | 529 MB/s |

LZ4 is faster on both sides at a slightly better ratio; zstd reaches a much better ratio while
decoding at half to a quarter of the speed. Lizard sits in between, and its decoder is the cheap
one: that is the niche the format was built for.

## The author's 2025 run

The benchmark in which the original author declared Lizard obsolete — an AMD EPYC 9554, the full
lz4/lz4hc/zstd/zlib/brotli comparison — is preserved as written in
[Author benchmarks 2025](Author-Benchmarks-2025). It is not comparable with the table above
(different machine, different tools) and is not updated by this line.

## What was measured and rejected

The experiments that did not make it into the code — Huffman on the offset streams, deeper chain
searches, a finer price model — are in [Findings](Findings), with their numbers, so nobody spends a
week rediscovering them.
