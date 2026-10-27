## What stays the same

lizard-ex is Lizard 2.1 with maintenance on top. Everything that defines compatibility is untouched:

- **The block format**, byte for byte, at every level.
- **The frame format**: magic, block headers, checksums, the end mark.
- **The API**: the same headers, the same function names, the same behaviour on error, the same `liblizard.so` major version.
- **The compression levels**: `-10` … `-49` mean the same thing, and the tuning is not changed.

A stream written by lizard-ex decodes with Lizard 2.1, and a Lizard 2.1 stream decodes with lizard-ex. Every release ships after running the round trip at every level, and the interoperability test decodes each build's streams with the other builds.

## What can differ

- **The binary**, obviously: different compiler, different code.
- **The compressed output of the 32-bit builds** at six levels compared with the 64-bit builds (`-10`, `-11`, `-20`, `-30`, `-31`, `-40` on the corpus used). The match finder works on offsets, so the word size changes which matches it finds. The format is the same and both decode everywhere; `make test-interop` asserts exactly this: same width ⇒ identical bytes, any width ⇒ decodable.
- **Streams produced before 2.2.1 vs after**, in principle, at the levels that reach `Lizard_highbit32(0)`: before, that call was undefined and could return a different value per compiler. The output on the corpora tested did not change, but it was not guaranteed to be identical either.

## What lizard-ex does not do

- It does not change the algorithm, the parsers or the tuning. If you want a better ratio or speed, the answer is a different compressor (see the note in [Home](Home)).
- It does not add a new format version. There is nothing to opt into.
- It does not promise ABI compatibility with a hypothetical future major version — the version number in the header is bumped when that happens, as usual.

## Verified, not assumed

`make test-interop` builds every target whose cross toolchain is installed (Linux x64, Linux i386, Linux arm64 and the mingw Windows binaries when present), compresses the same deterministic corpus with each build at every level and at every block size, and requires:

1. every stream decodes, byte for byte, with every build; and
2. builds that share a pointer width produce identical bytes.

On the five-target run that was done by hand for 2.2.0: 1700 decodes, no differences within a width, no stream that failed to decode anywhere.
