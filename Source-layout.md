# Source layout

| Path | What it is |
|---|---|
| `lib/` | the library: `lizard_compress.c`, `lizard_decompress.c`, `lizard_frame.c`, the parser headers, the public headers, the vendored entropy code (`entropy/`) and xxHash (`xxhash/`) |
| `lib/lizard_compress.h`, `lib/lizard_decompress.h` | block API |
| `lib/lizard_frame.h` | frame API |
| `lib/lizard_common.h` | shared parameters, levels table, types |
| `lib/lizard_parser_*.h` | the match finders and parsers, one per strategy |
| `programs/` | the command line tool: `lizardcli.c` (argument parsing), `lizardio.c` (file and stream I/O), `bench.c` (the `-b` benchmark mode), `datagen.c` (test data generator) |
| `programs/lizard.1` | man page |
| `tests/` | suites and harnesses: `test-fast.sh`, `test_binary.sh`, `test-fuzz.sh`, `test_interop.sh`, `test-valgrind.sh`, `test-poisoned-heap.sh`, `fullbench`, `fuzzer`, `frametest`, `fuzz_decode.c`, `mkblock.c`, `test_blocks.c` |
| `tests/build-matrix.sh` | builds the cross-target matrix used by `test-interop` |
| `tests/make_archive.py` | reproducible release archives |
| `doc/` | the block and frame format documents, and the release badge |
| `examples/` | small programs that link the library |
| `cmake_unofficial/` | CMake build for the library and tools |
| `contrib/djgpp` | DJGPP (DOS) build support, upstream |
| `.github/workflows/` | `ci.yml` (the push matrix), `fuzz-nightly.yml`, `release.yml` |
| `make-release.sh` | builds the tree, runs the checks and writes the source archive |
| `NEWS` | the changelog for this line, one section per release |
| `CHANGELOG` | the upstream changelog, kept from Lizard 2.1 |
| `README.md`, `LICENSE` | overview and license (dual: BSD 2-Clause in `lib/`, GPLv2 elsewhere) |

The public surface is the five headers in `lib/`: `lizard_compress.h`, `lizard_decompress.h`,
`lizard_frame.h`, `lizard_frame_static.h` and `lizard_common.h`. Everything under `lib/entropy/`
and `lib/xxhash/` is vendored from zstd and xxHash, with their licenses.
