# Installing

## Release archives

Each [release](https://github.com/YadeWira/lizard-ex/releases) attaches six archives and
`SHA256SUMS`:

| File | Contents |
|---|---|
| `lizard-ex-<v>-linux-x86_64.tar.gz` | `lizard` (built with gcc on Ubuntu 24.04), man page, NEWS, README, both licenses |
| `lizard-ex-<v>-linux-i386.tar.gz` | the same, 32-bit (`-m32`) |
| `lizard-ex-<v>-linux-arm64.tar.gz` | the same, for aarch64 Linux |
| `lizard-ex-<v>-windows-x64.zip` | static `lizard.exe` (mingw-w64), COPYING-programs.txt, LICENSE-lib.txt, NEWS |
| `lizard-ex-<v>-windows-x86.zip` | the same, 32-bit |
| `lizard-ex-<v>-macos-arm64.tar.gz` | `lizard` for Apple Silicon |

Every archive unpacks into a `lizard-ex-<v>-<target>/` directory. Download the archive and
`SHA256SUMS` into the same directory, then:

```sh
sha256sum -c --ignore-missing SHA256SUMS    # shasum -a 256 -c --ignore-missing on macOS
tar xf lizard-ex-2.3.2-linux-x86_64.tar.gz
sudo install -m 755 lizard-ex-2.3.2-linux-x86_64/lizard /usr/local/bin/
```

The archives are reproducible from the tag: the build sets `SOURCE_DATE_EPOCH` to the commit time
(the binary embeds `__DATE__`), and the tarballs are written with sorted entries, owner 0 and a
fixed timestamp.

## macOS

The binary is not signed or notarized. If a browser downloaded it, macOS may quarantine the file:

```sh
xattr -d com.apple.quarantine lizard
```

On Apple Silicon the binary must carry at least an ad-hoc signature; if `codesign` reports that it
has none, sign it locally:

```sh
codesign --force --sign - lizard
```

## Windows

Unzip and run `lizard.exe`. It is a static build: it needs no Visual C++ runtime. The binaries are
built and tested on a Windows runner (Windows Server 2022); Windows 7, 8 and XP are not claimed.

## Verify the installation

```sh
lizard -V
printf 'hello hello hello\n' > t.txt
lizard -29 t.txt && lizard -t t.txt.liz && lizard -d -c t.txt.liz | cmp - t.txt
```

The `selftest` command of the c-ex family is planned for the CLI update; until then the round trip
above is the check.

## Build from source

`make` (or `make all` for the library too) with a C99 compiler; see [Building](Building). To keep
the library in a custom prefix: `make install PREFIX=/usr/local`, and `pkg-config lizard` after
that.
