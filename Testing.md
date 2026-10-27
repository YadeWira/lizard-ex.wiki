Everything below runs on every push; the heavy cases are opt-in.

## The suites

| Command | What it does | Time |
|---|---|---|
| `make test-fast` | fullbench, frametest, a 20 s fuzzer run, and the command line cases for levels, multiple files, sparse files, frame concatenation and test mode | ~2 min |
| `make test-binary` | 234 checks on an **already built** program: every level, every block size, the frame options, stdin/stdout, multiple files, empty and one-byte inputs, a corrupted stream, missing files | ~1 min |
| `make test-interop` | builds every target whose toolchain is present and requires every stream to decode with every build, and same-width builds to produce identical bytes | ~7 min |
| `make test-fuzz` | builds the libFuzzer harness for the decoders with ASan and UBSan, seeds it with valid streams of every method and runs it | 60 s (+ build) |
| `make test-valgrind` | the bounded paths under memcheck, built with `-DLIZARD_RESET_MEM` | ~3 min |
| `make test-poisoned-heap` | the same input at every level with a zeroed heap and with `MALLOC_PERTURB_` set must give identical output | ~1 min |
| `make test` | the full historical suite, including the 6 GB and 3 GB cases | hours |

## What each one is for

- **`test-fast`** is the regression gate: every code path that the program can take, on small inputs.
- **`test-binary`** is the release gate, and it does not build anything: it takes a binary path, so it works on the artifacts CI produces and on a downloaded release.
- **`test-interop`** is the portability guarantee. Same width ⇒ same bytes; any width ⇒ decodable. The 32-bit builds differ from the 64-bit ones at six levels by design.
- **`test-fuzz`** looks for the opposite of the others: not "does valid data work" but "does invalid data fail cleanly". The harness feeds arbitrary bytes to the frame decoder whole, one byte at a time, and in chunks that follow the decoder's own hint, and to the block decoder. It found a read past the input in the LIZv1 literal copy within its first minute.
- **`test-valgrind`** catches leaks and reads of uninitialised memory. It builds with `-DLIZARD_RESET_MEM` because the match finder deliberately leaves its tables uninitialised and bounds-checks every value it reads; without the define memcheck reports those reads and buries anything real.
- **`test-poisoned-heap`** proves the output depends on the input only: a compressor that reads uninitialised memory fails here.

## CI

CI runs all of the above plus the compiler matrix: gcc and clang with `-Werror`, `clang -Wconversion`, UBSan, ASan+UBSan, Linux i386, Linux arm64 on a native runner, macOS arm64, and Windows built with mingw on Linux and executed on a Windows runner. See the badge in the README for the current state.

## Adding a test

- If it can run in a few minutes and needs no network, it belongs in one of the suites above so CI runs it.
- A test that reads a compressed stream must compare the decompressed bytes, not only the exit code.
- Anything a different compiler could get wrong (word size, endianness, alignment, uninitialised memory) belongs in `test-interop`, `test-poisoned-heap` or the fuzzer rather than in a one-off script.
