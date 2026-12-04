# Releases

All releases: <https://github.com/YadeWira/lizard-ex/releases>

The current release is **2.4.0** (2026-12-04). Every release keeps the block format, the frame
format, the API and the levels unchanged, and since 2.2.2 the compressed output is byte-identical
release to release.

| Tag | Date | Highlights |
|---|---|---|
| [v2.4.0](https://github.com/YadeWira/lizard-ex/releases/tag/v2.4.0) | 2026-12-04 | The c-ex CLI: `a`/`x`/`t`/`list`/`info`/`bench`/`selftest`, `-o`/`--output-dir`, atomic writes and verification, color/progress, `--max-output`. Format: unchanged. |
| [v2.3.3](https://github.com/YadeWira/lizard-ex/releases/tag/v2.3.3) | 2026-12-03 | The LIZv1 decoder read the length of a 254/255 match-length extension without checking that it fits in the input; a block ending right after the 254 read past it. Fixed, with one truncated block per branch in `tests/test_blocks.c`. Format: unchanged. |
| [v2.3.2](https://github.com/YadeWira/lizard-ex/releases/tag/v2.3.2) | 2026-10-29 | The block decoder did not shrink the output budget after a stored block, so a stored-then-compressed stream could write past the caller's buffer. Fixed; regression test in `tests/test_blocks.c`; block streams added to the fuzzer. Format: unchanged. |
| [v2.3.1](https://github.com/YadeWira/lizard-ex/releases/tag/v2.3.1) | 2026-10-27 | `Lizard_readStream()` now checks that the end of an uncompressed stream is inside the input. Found by the CI fuzzer. Format: unchanged. |
| [v2.3.0](https://github.com/YadeWira/lizard-ex/releases/tag/v2.3.0) | 2026-10-27 | Visual Studio projects removed; Windows is mingw-w64 only (`make windows`). Format: unchanged. |
| [v2.2.2](https://github.com/YadeWira/lizard-ex/releases/tag/v2.2.2) | 2026-10-27 | Three LZ4 1.10 primitives in the hot paths: about 8 % faster compression at `-10`/`-11`, same output. Format: unchanged. |
| [v2.2.1](https://github.com/YadeWira/lizard-ex/releases/tag/v2.2.1) | 2026-10-27 | Fixed a read past the input in the LIZv1 literal copy; added the decoder fuzzer and reproducible archives. Format: unchanged. |
| [v2.2.0](https://github.com/YadeWira/lizard-ex/releases/tag/v2.2.0) | 2026-10-27 | GitHub Actions replaces the dead CI services; mingw-w64 Windows builds; `-Werror`/`-Wconversion`; new `test-fast`, `test-binary`, `test-interop`; UB fixes found by the sanitizers. Format: unchanged. |
| [v2.1](https://github.com/YadeWira/lizard-ex/releases/tag/v2.1) | 2025-01-26 | The upstream Lizard 2.1 this line starts from. |

Each release attaches six binary archives (Linux x86_64, i386, arm64; Windows x64, x86; macOS
arm64) and `SHA256SUMS`; the archives are reproducible from the tag. See [Installing](Installing).

## Versioning

- `MAJOR.MINOR.PATCH`; patch releases fix bugs, minor releases change behaviour. The format does
  not change in 2.x.
- The shared library keeps major version 2 (`liblizard.so.2`).
- The version is available at compile time in `lib/lizard_compress.h`.

## Relationship to upstream

`lizard-ex` starts from [Lizard 2.1](https://github.com/inikep/lizard) and keeps its license,
formats and API. Fixes that are not fork-specific are worth sending upstream.
