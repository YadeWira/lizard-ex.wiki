# FAQ

**Is it lossless?**
Yes. The decoder reproduces the exact input bytes; the frame checksum verifies that by default.

**Can it read what Lizard 2.1 wrote?**
Yes, and Lizard 2.1 reads what this line writes. The block format, the frame format, the API and
the levels are unchanged. The one deliberate difference is that this line does not emit offsets
below 8, which Lizard 2.1's decoder copies wrong; it costs about 2 % of ratio at the fast levels.

**Which level should I use?**
`-10` if decompression speed is the constraint, `-19`/`-26` for a balance, `-49` for the best ratio.
See [Compression levels](Compression-levels) for the measured trade-offs.

**Is it faster than LZ4 or better than zstd?**
No, and this line does not try to be. LZ4 is faster on both sides at a slightly better ratio; zstd
reaches a much better ratio and decodes more slowly. Lizard sits in between. If you are choosing a
compressor for new data today, use zstd; Lizard's niche is data already in this format and
decoding on cheap cores.

**Can it detect a corrupted file?**
By default, yes: the frame carries an XXH32 checksum and `-t` verifies it. Streams written with
`--no-frame-crc` have no checksum, and a corruption in them can go unnoticed. The checksum is not
a signature: it detects accidental damage, not tampering.

**What happens with a truncated file?**
The decoder returns an error; `lizard -d` reports it and exits non-zero. It does not repair or
recover partial data.

**Does it use threads?**
No. The encoder and decoder are single-threaded, and the output does not depend on the machine or
on the number of CPUs. Contexts are independent, so different files can be processed from
different threads.

**32-bit and 64-bit builds produce different bytes. Is that a bug?**
No. The match finder works on offsets, and the word size changes which matches it finds. The
format is the same, both decode everywhere, and builds that share a pointer width produce
identical bytes. `make test-interop` checks exactly that.

**Does it work on big-endian machines?**
No. The format is little-endian and this line has no byte-swapping path.

**Where do I report a bug?**
Open an issue at <https://github.com/YadeWira/lizard-ex/issues> with:

- the version (`lizard -V`), platform and compiler;
- the exact command line;
- for a decoder problem, the smallest compressed stream that reproduces it;
- for a build problem, the `make` command and the compiler version.

For a security problem, say so in the issue title; do not attach data you cannot share.
