Lizard has four compression methods, selected by the absolute value of the level: `-10` to `-49`. The tens digit picks the method, the units digit picks how much effort to spend inside it.

| Levels | Method | What it is |
|---|---|---|
| `-10` … `-19` | fastLZ4 | LZ4-style 16-bit bytewise codewords, tuned for decompression speed |
| `-20` … `-29` | LIZv1 | 24-bit codewords, better ratio, about 75 % of the decompression speed |
| `-30` … `-39` | fastLZ4 + Huffman | the first method plus Huffman coding of the streams |
| `-40` … `-49` | LIZv1 + Huffman | the second method plus Huffman, the best ratio this library produces |

Inside a group, a higher level spends more time in the match finder: faster parsers first, then hash chains, then optimal parsing with prices.

## Choosing one

- **Decompression speed is the constraint.** `-10` … `-13`. This is where Lizard differs from the others: it decodes without SSE/AVX, which is an advantage on older or simpler cores.
- **A balance.** `-17` … `-20`. Around 37 % on Silesia with decompression still above 1.9 GB/s on the original author's machine.
- **Ratio, and you still care about decoding.** `-30` … `-35`: Huffman gains a few points over `-10` … `-19` and keeps decoding fast.
- **Best ratio.** `-45` … `-49`. Comparable to zlib and low levels of zstd/brotli, but much slower to compress.

Two tables: the one in the [README](https://github.com/YadeWira/lizard-ex#benchmarks) was measured for this line on an Intel Xeon E5-2697A v4, with lizard-ex 2.3.0, LZ4 1.10.0 and zstd 1.5.7 on the same corpus; the [author's 2025 run](Author-Benchmarks-2025) is the full lzbench comparison on an AMD EPYC 9554 that led him to declare Lizard obsolete. In both, the conclusion is the same: LZ4 is faster at a slightly better ratio and zstd reaches a much better ratio, so pick Lizard when you already have the data in this format, or when you need decompression the CPU can do cheaply.

## Speed in this line

2.2.2 took three primitives from LZ4 1.10 without changing the output: the match-length counter, a wider literal copy in the encoder and a wider match copy in the decoder. On silesia.tar (212 MB), best of six interleaved runs:

| Level | 2.2.1 | 2.2.2 |
|---|---|---|
| `-10` | 416 MB/s | 451 MB/s |
| `-11` | 229 MB/s | 244 MB/s |

Levels `-12` … `-49` are unchanged within noise, and the compressed output is byte-identical, so the ratio is identical too.

## Block sizes

`-B1` … `-B7` set the maximum block size: 128 KB, 256 KB, 1 MB, 4 MB (default), 16 MB, 64 MB, 256 MB. Bigger blocks mean a better ratio and more memory; decompression speed is mostly unaffected.

`-BD` links blocks: each block may reference the previous one, which improves the ratio on large files at the cost of a slightly slower decoder.

## Determinism

For a given pointer width, the compressed output does not depend on the compiler, the operating system or the CPU: the 64-bit builds (Linux x86_64, Linux arm64, Windows x64) produce identical bytes, and the 32-bit builds (Linux i386, Windows x86) agree with each other. The 32-bit and 64-bit streams may differ at six levels, because the match finder works on offsets and the word size changes which matches it finds — the format is the same and every stream is portable. This is checked by `make test-interop`, see [Testing](Testing).
