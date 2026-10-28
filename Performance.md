Performance
=====

What this line improves, what it measured, and — more useful — what it tried
and rejected, so nobody spends a week rediscovering it.

## The numbers that matter

Measured for this line on a single core of an Intel Xeon E5-2697A v4 at
2.60 GHz, on `silesia.tar`, best of six interleaved runs. The full table is in
the [README](https://github.com/YadeWira/lizard-ex#benchmarks).

| Compressor | Ratio | Compression | Decompression |
|---|---|---|---|
| lizard-ex `-10` | 2.050 | 445 MB/s | 2560 MB/s |
| lz4 1.10.0 `-1` | 2.101 | 530 MB/s | 3314 MB/s |
| zstd 1.5.7 `-1` | 2.892 | 1057 MB/s | 947 MB/s |

LZ4 wins both sides at a slightly better ratio; zstd buys ratio with
decompression speed. Lizard sits in between, and its decoder is the cheap one:
that is the niche the format was built for.

## What was gained

- **2.2.2**: three primitives taken from LZ4 1.10 — the match-length counter,
  a wider literal copy in the encoder, a wider match copy in the decoder —
  worth about **8 % compression speed at `-10` and `-11`** with **byte-identical
  output**. Free: no format change, no compatibility cost, ratio identical.
- **2.3.1**: a decoder fix (a corrupt stream could point the literals stream
  past the input). Not speed, but it is why the fuzzer runs in CI.

## What was measured and rejected

Everything here is encoder-side and stays inside the format, so the trade-offs
are real choices, not limitations.

### Huffman on the stream of offsets (`LIZARD_FLAG_OFFSET16`/`OFFSET24`)

The block header can mark the 16- and 24-bit offset streams as Huffman-coded,
and the decoder honours it; the encoder had it commented out. Enabling it for
levels `-40` to `-49`:

| Level | Size | Compression | Decompression |
|---|---|---|---|
| `-40` | −2.4 % | −7 % | −7 % |
| `-41` | −1.2 % | −2 % | −6 % |
| `-42` | −1.0 % | −7 % | −10 % |
| `-43` | −1.1 % | −9 % | −7 % |
| `-49` | −0.5 % | ~0 | −7 % |

About 1 % of size for 7-10 % of decompression speed, at every level. In a
library whose reason to exist is decompression speed, that is a bad trade.
**Rejected.** Levels `-30` to `-39` are unaffected either way: with LZ4
codewords the offsets live inside the literals stream, so those streams are
never used.

### Deeper chain search (`searchDepth` in `Lizard_defaultParameters`)

| Level | silesia.tar | 48 MB of real documents | Compression cost |
|---|---|---|---|
| `-24` (2 → 4) | −4.7 % | −0.5 % | −16 % |
| `-25` (8 → 16) | −3.4 % | −0.2 % | −12 % |
| `-26` (8 → 16) | −3.3 % | −0.3 % | −14 % |

Strong on a corpus with many long-range matches, almost nothing on documents.
As a default it is overfitting to one corpus. **Rejected as a default.**

### Offsets below 8

Legal in the format, worth about 2.3 % of ratio and 7-28 % of compression
speed, and **unreadable by Lizard 2.1's decoder** (it copies a match with two
8-byte loads and assumes an offset of at least 8). This is the one thing that
would need a new format; see [Compatibility](Compatibility).

## What is left, and why it stops here

- **A finer price model.** The `-23` … `-29` and `-43` … `-49` parsers price
  literals and tokens with an integer `log2` (`Lizard_highbit32`), one bit of
  resolution. A fixed-point table (8 fractional bits) would give the parser
  better information, and it costs nothing in decompression speed. It is the
  only lever with a good profile left, and it is a careful afternoon of work
  with an uncertain result: worth doing only if someone wants it.
- **The frame checksum.** The content checksum is about half the cost of
  decoding a frame: 2542 MB/s without it, 1354 MB/s with it. It is XXH32 and
  it is fixed by the format; xxHash 0.8.5 is *slower* than the 0.6.2 in the
  tree for XXH32, and a hardware CRC32C would be a different checksum (a new
  format). If throughput matters more than integrity, `--no-frame-crc` doubles
  the decoding speed.
- **SIMD.** The decoder already runs at about 2.5 GB/s on a block, and the
  compiler already emits 16-byte `movdqu`/`movups` for the copies. Hand-written
  assembly would produce the same instructions; see the measurements above for
  where the time actually goes.
