# Compression levels

Lizard has four compression methods, selected by the tens digit of the level (`-10` … `-49`). The
units digit picks how much effort to spend inside the method.

| Levels | Method | What it is |
|---|---|---|
| `-10` … `-19` | fastLZ4 | LZ4-style 16-bit codewords, tuned for decompression speed |
| `-20` … `-29` | LIZv1 | 24-bit codewords, better ratio, about 75 % of the decompression speed |
| `-30` … `-39` | fastLZ4 + Huffman | the first method plus Huffman coding of the literals |
| `-40` … `-49` | LIZv1 + Huffman | the second method plus Huffman, the best ratio this library produces |

Inside a group, a higher level spends more time in the match finder: fast parsers first, then hash
chains, then optimal parsing with prices.

## Choosing one

- **Decompression speed is the constraint:** `-10` … `-13`. This is where Lizard differs: it
  decodes without SSE/AVX, which helps on older or simpler cores.
- **A balance:** `-17` … `-20`.
- **Ratio, and decoding still matters:** `-30` … `-35`.
- **Best ratio:** `-45` … `-49`. Comparable to zlib and low levels of zstd/brotli, much slower to
  compress.

The measured trade-offs, on `silesia.tar` with lizard-ex 2.3.0 (Intel Xeon E5-2697A v4, 2.60 GHz,
gcc 14.2, best of three):

| Level | Size | Ratio (x) | Compression | Decompression |
|---|---|---|---|---|
| `-10` | 103.4 MB | 2.050 | 445 MB/s | 2560 MB/s |
| `-12` | 86.2 MB | 2.458 | 117 MB/s | 2458 MB/s |
| `-16` | 79.4 MB | 2.671 | 42.8 MB/s | 2458 MB/s |
| `-19` | 77.4 MB | 2.738 | 4.1 MB/s | 2413 MB/s |
| `-20` | 96.9 MB | 2.187 | 326 MB/s | 1758 MB/s |
| `-26` | 72.5 MB | 2.925 | 6.4 MB/s | 1529 MB/s |
| `-30` | 85.8 MB | 2.471 | 329 MB/s | 1137 MB/s |
| `-40` | 80.8 MB | 2.622 | 240 MB/s | 1049 MB/s |
| `-49` | 60.7 MB | 3.490 | 1.9 MB/s | 1084 MB/s |

Full table with LZ4 and zstd on the same machine: [Benchmarks](Benchmarks).

## Block sizes and linked blocks

`-B1` … `-B7` set the maximum block size: 128 KB, 256 KB, 1 MB, 4 MB (default), 16 MB, 64 MB,
256 MB. Bigger blocks mean a better ratio and more memory; decompression speed is mostly
unaffected.

`-BD` links blocks: each block may reference the previous one, which improves the ratio on large
files at the cost of a slightly slower decoder.

## Determinism

For a given pointer width, the compressed output does not depend on the compiler, the operating
system or the CPU: the 64-bit builds (Linux x86_64, Linux arm64, Windows x64) produce identical
bytes, and the 32-bit builds (Linux i386, Windows x86) agree with each other. 32-bit and 64-bit
streams may differ at six levels (`-10`, `-11`, `-20`, `-30`, `-31`, `-40` on the tested corpus)
because the match finder works on offsets and the word size changes which matches it finds. The
format is the same and every stream is portable; `make test-interop` checks both properties.

## Speed in this line

2.2.2 took three primitives from LZ4 1.10 without changing the output: the match-length counter, a
wider literal copy in the encoder and a wider match copy in the decoder. On `silesia.tar`, best of
six interleaved runs:

| Level | 2.2.1 | 2.2.2 |
|---|---|---|
| `-10` | 416 MB/s | 451 MB/s |
| `-11` | 229 MB/s | 244 MB/s |

The other levels are unchanged within noise, and the output is byte-identical, so the ratio is
identical too.
