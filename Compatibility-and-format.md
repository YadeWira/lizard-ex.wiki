# Compatibility and format

`lizard-ex` is Lizard 2.1 with maintenance on top. Everything that defines compatibility is
untouched:

- **The block format**, byte for byte, at every level.
- **The frame format**: magic `0x184D2206`, block headers, checksums, the end mark.
- **The API**: the same headers, function names, error behaviour and `liblizard.so.2`.
- **The compression levels**: `-10` … `-49` mean the same thing, with the same tuning.
- **The compressed output**: since 2.2.2 it is byte-identical from release to release.

**Every stream any version of this line wrote still decodes**, and a stream written here stays
inside what Lizard 2.1's decoder handles: the formats are identical and this line does not emit the
offsets below 8 that 2.1 copies wrong. That direction is by construction, not exercised against an
upstream 2.1 binary. Interchange **across builds of this line** is what `make test-interop` checks.

## What can differ

- **The binary**: different compiler and code.
- **The output of 32-bit builds** at six levels compared with 64-bit builds (`-10`, `-11`, `-20`,
  `-30`, `-31`, `-40` on the tested corpus). The match finder works on offsets, so the word size
  changes which matches it finds. Both decode everywhere, and `make test-interop` requires
  same-width builds to be identical.
- **Streams from before 2.2.1** at the levels that reach `Lizard_highbit32(0)`: that call was
  undefined before and could return a different value per compiler. The output on the tested
  corpora did not change, but it was not guaranteed.

## Format documents

The reference is in the repository:

- [`doc/lizard_Block_format.md`](https://github.com/YadeWira/lizard-ex/blob/main/doc/lizard_Block_format.md)
- [`doc/lizard_Frame_format.md`](https://github.com/YadeWira/lizard-ex/blob/main/doc/lizard_Frame_format.md)

The frame checksum is XXH32 over the decoded content and is enabled by default; `--no-frame-crc`
removes it from new streams. A frame may store the original size (`--content-size`); otherwise the
decoder learns it from the blocks. Frames can be concatenated: the decoder reads them in sequence.

## What this line deliberately does not do

- **Emit offsets below 8.** They are legal in the format, and the 2.2.1+ decoders read them, but
  Lizard 2.1's decoder copies them wrong (it assumes an offset of at least 8). Using them would
  gain about 2 % of ratio at the fast levels and 7–28 % of compression speed, and would break "a
  stream written here decodes with Lizard 2.1" at exactly the fast levels (`-10`, `-11`, `-30`,
  `-31`). It is the change a 3.0 could make.
- **Support Visual Studio.** The projects were removed in 2.3.0; Windows is mingw-w64 only.
- **Change the algorithm or the tuning.** No new parser, no retuned level, no new format version.
- **Promise ABI compatibility with a hypothetical future major version.** The header version is
  bumped when that happens.

## Verified, not assumed

`make test-interop` builds every target whose cross toolchain is installed (Linux x64, i386, arm64,
and the mingw binaries when present), compresses the same deterministic corpus with each build at
every level and block size, and requires:

1. every stream to decode, byte for byte, with every build; and
2. builds that share a pointer width to produce identical bytes.

The five-target run done by hand for 2.2.0: 1700 decodes, no differences within a width, and no
stream that failed to decode anywhere. The same check runs in CI's `interop` job with the
toolchains it can install.
