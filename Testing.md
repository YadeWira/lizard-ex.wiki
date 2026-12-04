# Testing

Everything below runs on every push except the multi-gigabyte cases and the long nightly fuzz run.

## The suites

| Command | What it does | Time |
|---|---|---|
| `make test-fast` | fullbench, frametest, a 20 s fuzzer run, the block regression test, and the command line cases for levels, multiple files, sparse files, frame concatenation and test mode | ~2 min |
| `make test-binary` | 261 checks on an **already built** program: every level, every block size, the frame options, stdin/stdout, multiple files, empty and one-byte inputs, a corrupted stream, missing files | ~1 min |
| `make test-interop` | builds every target whose toolchain is present and requires every stream to decode with every build, and same-width builds to produce identical bytes | ~7 min |
| `make test-fuzz` | builds the libFuzzer harness for the decoders with ASan and UBSan, seeds it with valid streams of every method, and runs it | 60 s (+ build) |
| `make test-valgrind` | the bounded paths under memcheck, built with `-DLIZARD_RESET_MEM` | ~3 min |
| `make test-poisoned-heap` | the same input at every level with a zeroed heap and with `MALLOC_PERTURB_` set must give identical output | ~1 min |
| `make test` | the full historical suite, including the 6 GB and 3 GB cases | hours |

## What each one is for

- **`test-fast`** is the regression gate: every code path the program can take, on small inputs. It
  includes `tests/test_blocks.c`, which builds by hand the streams that exposed the
  stored-block output budget (2.3.2) and the truncated match-length extension
  (2.3.3), and requires the decoder to reject them.
- **`test-binary`** is the release gate, and it does not build anything: it takes a binary path, so
  it works on the artifacts CI produces and on a downloaded release.
- **`test-interop`** is the portability guarantee: same width ⇒ same bytes; any width ⇒ decodable.
- **`test-fuzz`** looks for the opposite of the others: not "does valid data work" but "does
  invalid data fail cleanly". The harness feeds arbitrary bytes to the frame decoder whole, one
  byte at a time and in chunks that follow the decoder's own hint, and to the block decoder. Its
  findings are listed in [Safety and robustness](Safety-and-robustness).
- **`test-valgrind`** catches leaks and reads of uninitialised memory. It builds with
  `-DLIZARD_RESET_MEM` because the match finder deliberately leaves its tables uninitialised and
  bounds-checks every value it reads; without the define, memcheck reports those reads and buries
  anything real.
- **`test-poisoned-heap`** proves the output depends on the input only: a compressor that reads
  uninitialised memory fails here.

## CI

Every push runs the compiler matrix and the suites in `.github/workflows/ci.yml`: gcc and clang
with `-Werror`, `clang -Wconversion`, UBSan, ASan+UBSan; Linux i386, Linux arm64 on a native
runner, macOS arm64; Windows x86 and x64 built with mingw-w64 and checked on a Windows runner; the
interoperability matrix; valgrind; the poisoned-heap run; and two minutes of decoder fuzzing. The
sanitizer jobs run a reduced `test-fast` (`LIZARD_QUICK=1`).

A nightly job (`fuzz-nightly.yml`) runs the decoder fuzzer for fifteen minutes and restores the
corpus from the previous night, so each run starts where the last one ended.

## Adding a test

- If it runs in a few minutes and needs no network, it belongs in one of the suites above so CI
  runs it.
- A test that reads a compressed stream must compare the decompressed bytes, not only the exit
  code.
- Anything a different compiler could get wrong (word size, endianness, alignment, uninitialised
  memory) belongs in `test-interop`, `test-poisoned-heap` or the fuzzer rather than in a one-off
  script.
