# Findings

Experiments that were measured and rejected, so nobody spends a week rediscovering them. All are
encoder-side and stay inside the format unless noted; the trade-offs are real choices, not
limitations of the format.

## Huffman on the offset streams

The block header can mark the 16- and 24-bit offset streams as Huffman-coded, and the decoder
honours it; the encoder had it commented out. Enabling it for levels `-40` … `-49` on the test
corpus:

| Level | Size | Compression | Decompression |
|---|---|---|---|
| `-40` | −2.4 % | −7 % | −7 % |
| `-41` | −1.2 % | −2 % | −6 % |
| `-42` | −1.0 % | −7 % | −10 % |
| `-43` | −1.1 % | −9 % | −7 % |
| `-49` | −0.5 % | ~0 | −7 % |

About 1 % of size for 7–10 % of decompression speed at every level. In a library whose reason to
exist is decompression speed, that is a bad trade. **Rejected.** Levels `-30` … `-39` are
unaffected either way: with LZ4 codewords the offsets live inside the literals stream, so those
streams are never used.

## Deeper chain search

Raising `searchDepth` in `Lizard_defaultParameters`:

| Level | silesia.tar | 48 MB of real documents | Compression cost |
|---|---|---|---|
| `-24` (2 → 4) | −4.7 % | −0.5 % | −16 % |
| `-25` (8 → 16) | −3.4 % | −0.2 % | −12 % |
| `-26` (8 → 16) | −3.3 % | −0.3 % | −14 % |

Strong on a corpus with many long-range matches, almost nothing on documents. As a default it
overfits one corpus. **Rejected as a default.**

## Offsets below 8

Legal in the format, worth about 2.3 % of ratio and 7–28 % of compression speed, and **unreadable
by Lizard 2.1's decoder**, which copies a match with two 8-byte loads and assumes an offset of at
least 8. This is the one change that would need a new format; see
[Compatibility and format](Compatibility-and-format).

## What is left, and why it stops here

- **A finer price model.** The `-23` … `-29` and `-43` … `-49` parsers price literals and tokens
  with an integer `log2` (`Lizard_highbit32`), one bit of resolution. A fixed-point table with 8
  fractional bits would give the parser better information and costs nothing in decompression
  speed. It is the only lever with a good profile left, and it is a careful afternoon with an
  uncertain result.
- **The frame checksum.** The content checksum is about half the cost of decoding a frame:
  2542 MB/s without it, 1354 MB/s with it. It is XXH32 and fixed by the format; xxHash 0.8.5 is
  slower than the 0.6.2 in the tree for XXH32, and a hardware CRC32C would be a different checksum
  (a new format). If throughput matters more than integrity, `--no-frame-crc` roughly doubles the
  decoding speed.
- **SIMD.** The decoder already runs at about 2.5 GB/s on a block, and the compiler emits 16-byte
  loads and stores for the copies. Hand-written assembly would produce the same instructions.

## The 2.2.2 gain

Three primitives taken from LZ4 1.10 — the match-length counter, a wider literal copy in the
encoder and a wider match copy in the decoder — are worth about **8 % compression speed at `-10`
and `-11`** with **byte-identical output**. No format change, no ratio cost. That one was
accepted.
