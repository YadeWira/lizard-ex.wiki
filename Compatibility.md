## What stays the same

lizard-ex is Lizard 2.1 with maintenance on top. Everything that defines compatibility is untouched:

- **The block format**, byte for byte, at every level.
- **The frame format**: magic, block headers, checksums, the end mark.
- **The API**: the same headers, the same function names, the same behaviour on error, the same `liblizard.so` major version.
- **The compression levels**: `-10` … `-49` mean the same thing, and the tuning is not changed.
- **The compressed output**: since 2.2.2 it is byte-identical from release to release (2.2.2 itself produces the same bytes as 2.2.1 at all 40 levels; 2.2.1 only fixed bugs that did not change valid output).

A stream written by lizard-ex decodes with Lizard 2.1, and a Lizard 2.1 stream decodes with lizard-ex. Every release ships after running the round trip at every level, and the interoperability test decodes each build's streams with the other builds.

## What can differ

- **The binary**, obviously: different compiler, different code.
- **The compressed output of the 32-bit builds** at six levels compared with the 64-bit builds (`-10`, `-11`, `-20`, `-30`, `-31`, `-40` on the corpus used). The match finder works on offsets, so the word size changes which matches it finds. The format is the same and both decode everywhere; `make test-interop` asserts exactly this: same width ⇒ identical bytes, any width ⇒ decodable.
- **Streams produced before 2.2.1 vs after**, in principle, at the levels that reach `Lizard_highbit32(0)`: before, that call was undefined and could return a different value per compiler. The output on the corpora tested did not change, but it was not guaranteed to be identical either.

## What this line deliberately does not do

- **Emit offsets below 8.** They are legal in the format, and the 2.2.1+ decoders read them, but Lizard 2.1's decoder copies them wrong (it assumes an offset of at least 8). Using them would gain about 2 % of ratio at the fast levels and 7-28 % of compression speed, and would break "a stream written here decodes with Lizard 2.1" for exactly the levels that use the fast parsers (`-10`, `-11`, `-30`, `-31`). Not worth it in a maintenance line: it is the change a 3.0 could make.
- **Support Visual Studio.** The projects were removed in 2.3.0; Windows is mingw-w64 only. They were never part of the matrix, and they needed a toolset override to build on any current machine.
- **Change the algorithm or the tuning.** No new parser, no retuned level, no new format version. If you want a better ratio, the answer is a different compressor.
- **Promise ABI compatibility with a hypothetical future major version.** The version number in the header is bumped when that happens, as usual.

## Verified, not assumed

`make test-interop` builds every target whose cross toolchain is installed (Linux x64, Linux i386, Linux arm64, and the mingw Windows binaries when present), compresses the same deterministic corpus with each build at every level and at every block size, and requires:

1. every stream decodes, byte for byte, with every build; and
2. builds that share a pointer width produce identical bytes.

On the five-target run done by hand for 2.2.0: 1700 decodes, no differences within a width, no stream that failed to decode anywhere.
