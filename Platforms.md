# Platforms

| System | Architecture | Status | Tested by |
|---|---|---|---|
| Linux | x86_64 | Supported | CI: gcc, clang, `-Werror`, `-Wconversion`, UBSan, ASan+UBSan |
| Linux | i386 | Supported | CI (`gcc -m32`, multilib) |
| Linux | arm64 | Supported | CI on a native arm64 runner |
| macOS | arm64 | Supported | CI (`macos-latest`, Apple Silicon) |
| Windows | x86_64 | Supported | CI: mingw-w64 cross build, 261 checks on a Windows runner |
| Windows | x86 | Supported | CI: mingw-w64 cross build, 261 checks on a Windows runner |
| macOS | Intel | Not built | Use a source build on the target |
| Windows | 7 / XP | Not claimed | Not tested here; use at your own risk |
| Other POSIX | — | Should build | Not in CI |

Only little-endian targets are built and tested. The entropy and format helpers are endian-aware
(`MEM_readLE*`/`MEM_writeLE*`), but big-endian targets have not been built or validated, so they
are not claimed. The Windows binaries are statically linked and need no Visual C++ runtime.

## What CI checks

Every push runs sixteen jobs (about twelve minutes):

- Linux x86_64: gcc and clang, plain, `-Werror`, `clang -Wconversion`, UBSan, and gcc
  ASan+UBSan. The sanitizer jobs run a reduced `test-fast`.
- Linux i386 (`gcc -m32`) and Linux arm64 on a native runner: build and `test-fast`.
- macOS arm64: build and `test-fast`.
- Windows x86_64 and x86: cross-compiled with mingw-w64 on Linux, then the 261 checks of
  `tests/test_binary.sh` run on a real Windows runner.
- Cross-build interoperability (`make test-interop`) with the toolchains the runner can install.
- Decoder fuzzing for two minutes, valgrind, and the poisoned-heap check.

A nightly job runs the decoder fuzzer for fifteen minutes with a carried-over corpus.

## Extras

Windows XP and Windows 7 are not claimed: the binaries are built and tested on the current Windows
runner, and no XP/7 machine is part of this project's testing. If you need those systems, build
from source with a toolchain that supports them and run `make test-fast` there; report what you
find.
