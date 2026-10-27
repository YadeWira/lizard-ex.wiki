## One command

```sh
make              # the program
make all          # the library and the program
make -C lib       # just the library
```

## Platforms

| Platform | Toolchain | How |
|---|---|---|
| Linux x86_64 | gcc, clang | `make` |
| Linux i386 | `gcc -m32` (multilib) or `i686-linux-gnu-gcc` | `make CC="gcc -m32"` |
| Linux arm64 | gcc, clang | `make` |
| macOS arm64 | clang | `make CC=clang` |
| Windows x86_64 | mingw-w64 | `make windows` |
| Windows x86 | mingw-w64 | `make windows WINCC=i686-w64-mingw32-gcc` |

## Windows does not need Visual Studio

`make windows` cross-compiles a **statically linked** `lizard.exe` with mingw-w64 from any POSIX host. That is the toolchain the release binaries come from, and CI runs those binaries on a real Windows runner (234 checks each) before they are attached to a release.

The MSVC projects in `visual/VS2010/` are still in the tree for people who build inside Visual Studio, and they build with the installed toolset (the project no longer pins the VS2010 one). Nothing in this line depends on them: no job builds with MSVC.

## CMake

`cmake_unofficial/` has a CMakeLists.txt that produces the library and the tools on any generator, including Visual Studio and Ninja.

## Flags

- `CC`, `CFLAGS`, `CPPFLAGS`, `LDFLAGS` behave as usual.
- **`MOREFLAGS`** is appended to the Makefiles' own warning set. Use it for `-Werror`, sanitizers or `-O1`, because passing `CFLAGS` on the command line replaces the warning flags instead of extending them.

```sh
make MOREFLAGS="-Werror"
make CC=clang MOREFLAGS="-O1 -g -fsanitize=address,undefined"
```

## Releases and reproducibility

Each release ships archives for the six targets plus `SHA256SUMS`. They are reproducible from the tag: the build sets `SOURCE_DATE_EPOCH` to the commit time (the binary embeds `__DATE__`), and `tests/make_archive.py` writes the archive with sorted entries, owner 0 and a fixed timestamp — including the gzip header, which is why the packing is done in Python rather than with `tar` (macOS ships bsdtar, which lacks the GNU options for this).
