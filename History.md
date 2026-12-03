# History

## Upstream

Lizard (formerly LZ5) was written by Przemyslaw Skibinski (inikep) as a lossless compressor with
very fast decompression. It contains four compression methods:

- fastLZ4: levels `-10` … `-19`, LZ4-style codewords for fast decompression;
- LIZv1: levels `-20` … `-29`, 24-bit codewords for a better ratio;
- fastLZ4 + Huffman: levels `-30` … `-39`;
- LIZv1 + Huffman: levels `-40` … `-49`, the best ratio.

The library is based on the widely used LZ4 by Yann Collet, but the Lizard format is not
compatible with LZ4. It is provided under the BSD 2-Clause license for `lib/` and GPLv2 for the
rest, as stated in each file. The decompression speed is achieved without SSE or AVX.

The upstream changelog for 2.1 and earlier is in [`CHANGELOG`](https://github.com/YadeWira/lizard-ex/blob/main/CHANGELOG).

## The 2025 update

In 2017, Lizard 1.0 filled a niche between LZ4 and zstd in ratio and in compression and
decompression speed. In 2025 the original author published a benchmark showing that LZ4 and zstd
had advanced enough that Lizard was "outdated and effectively obsolete". That is accurate for the
algorithm, and this line does not dispute it.

`lizard-ex` starts from Lizard 2.1 and does not change the algorithm, the tuning or the format. It
keeps the format readable, the code buildable and the behaviour portable for the data and the
programs that already use it. If you are choosing a compressor today, read the author's note and
use zstd. The benchmark is preserved as written in [Author benchmarks 2025](Author-Benchmarks-2025).

## This line

The releases, and whether the format changed in each, are in [Releases](Releases). The policy for
what is accepted and how a release is made is in [Maintenance](Maintenance).
