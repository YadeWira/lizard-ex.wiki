# Building

## One command

```sh
make              # the program
make all          # the library and the program
make -C lib       # just the library
```

A C99 compiler and `make` are enough; there are no external dependencies.

## Platforms and toolchains

| Platform | Toolchain | Command |
|---|---|---|
| Linux x86_64 | gcc, clang | `make` |
| Linux i386 | `gcc -m32` (multilib) or `i686-linux-gnu-gcc` | `make CC="gcc -m32"` |
| Linux arm64 | gcc, clang | `make` |
| macOS arm64 | clang | `make CC=clang` |
| Windows x86_64 | mingw-w64 | `make windows` |
| Windows x86 | mingw-w64 | `make windows WINCC=i686-w64-mingw32-gcc` |

## Windows does not need Visual Studio

`make windows` cross-compiles a **statically linked** `lizard.exe` with mingw-w64 from any POSIX
host. That is the toolchain the release binaries come from, and CI runs those binaries on a real
Windows runner (261 checks each) before they are attached to a release.

**Visual Studio is not supported.** The projects in `visual/` were removed in 2.3.0: they were the
only build path that needed MSVC, and maintaining a second Windows toolchain bought nothing that
mingw-w64 does not do. The C sources still carry their `_MSC_VER` branches — that is compiler
portability, some of it in the entropy code vendored from zstd — but nothing here builds or is
tested with MSVC.

## Flags

- `CC`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS` behave as usual.
- **`MOREFLAGS`** is appended to the Makefiles' own warning set. Use it for `-Werror`, sanitizers
  or `-O1`, because a `CFLAGS` on the command line replaces the warning flags instead of
  extending them.

```sh
make MOREFLAGS="-Werror"
make CC=clang MOREFLAGS="-O1 -g -fsanitize=address,undefined"
```

## CMake

`cmake_unofficial/` has a CMakeLists.txt that builds the library and the tools with the usual
generators. It is not the supported Windows path: use `make windows`.

## Install

```sh
make install PREFIX=/usr/local
```

installs the headers, `liblizard.a`, `liblizard.so` and `liblizard.pc` (then `pkg-config lizard`).

## Releases and reproducibility

Each release ships archives for the six targets plus `SHA256SUMS`. They are reproducible from the
tag: the build sets `SOURCE_DATE_EPOCH` to the commit time (the binary embeds `__DATE__`), and
`tests/make_archive.py` writes the archive with sorted entries, owner 0 and a fixed timestamp —
including the gzip header, which is why the packing is done in Python rather than with `tar`.
