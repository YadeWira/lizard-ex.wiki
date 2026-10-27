## Build

```sh
make                       # lib/liblizard.{a,so} and programs/lizard
make all                   # the library too (default target only builds the program)
```

Compiler and flags are the usual `CC`, `CFLAGS`, `MOREFLAGS` and `LDFLAGS`. `MOREFLAGS` is the one to use for extra flags, because the Makefiles append their own warning set to it:

```sh
make CC=clang MOREFLAGS="-Werror"
```

Windows, from any POSIX host, without Visual Studio:

```sh
make windows                               # lizard.exe, x86_64, statically linked
make windows WINCC=i686-w64-mingw32-gcc     # the 32-bit one
```

## Command line

```
lizard [arg] [input] [output]
```

| Argument | Meaning |
|---|---|
| `-10` … `-49` | compression level, see [Compression levels](Compression-Levels) |
| `-d` | decompress (default when the name ends in `.liz`) |
| `-z` | force compression |
| `-f` | overwrite without asking |
| `-t` | test the integrity of a compressed file |
| `-c` | write to standard output even if it is a console |
| `-m` | multiple input files, output names derived from the inputs |
| `-r` | recurse into directories (implies `-m`) |
| `-B#` | block size: 1 = 128 KB, 2 = 256 KB, 3 = 1 MB, 4 = 4 MB (default), 5 = 16 MB, 6 = 64 MB, 7 = 256 MB |
| `-BD` | linked blocks, better ratio at slightly slower decompression |
| `--no-frame-crc` | do not store the content checksum |
| `--content-size` | store the original size in the frame |
| `--[no-]sparse` | sparse output for zero runs (default: on for files) |
| `-V` | print the version |
| `-h` / `-H` | help, short and long |

Pipes work as expected:

```sh
lizard -19 < input > output.liz
lizard -d -c output.liz | less
```

## From C

```c
#include "lizard_compress.h"
#include "lizard_decompress.h"

int bound = Lizard_compressBound(srcSize);
int csize = Lizard_compress(src, dst, srcSize, bound, 29);
int dsize = Lizard_decompress_safe(dst, out, csize, outCapacity);   /* negative if damaged */
```

`Lizard_decompress_safe` never writes past `outCapacity` and never reads past `csize`; a damaged stream returns a negative value instead of crashing. See [Library API](Library-API).

## Link it

```sh
cc -o myprog myprog.c -llizard -I/usr/local/include -L/usr/local/lib
pkg-config --cflags --libs lizard     # after make install
```
