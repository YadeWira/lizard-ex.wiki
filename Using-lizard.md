# Using lizard

`lizard` is zstd-style: options first, then the input and (optionally) the output. With a named
input and no output it derives the name (`file` → `file.liz`, `x file.liz` → `file`). Use `-c`,
`--stdout` or `-` to work with pipes.

## Commands

| command | what it does |
|---|---|
| `lizard a FILE...` | compress (alias of `-z`); `FILE` → `FILE.liz` |
| `lizard x FILE...` | decompress (alias of `-d`); `FILE.liz` → `FILE` |
| `lizard t FILE...` | decode and verify in memory; writes nothing |
| `lizard list FILE...` | one line per frame: compressed size, original size if stored, checksum, block size |
| `lizard info FILE...` | describe any file; a foreign file exits 0 |
| `lizard bench FILE...` | benchmark compression and decompression (the `-b` mode) |
| `lizard selftest` | internal block round trips |
| `lizard --version`, `-V` | version, compiler and system |
| `lizard --help`, `-h` | usage; `lizard a --help` for one command |

The first bare argument equal to a command is the command; a file named `a`, `x` or `t` is passed
as `./a` or after `--`.

```sh
lizard a file                    # -> file.liz
lizard x file.liz                # -> file
lizard t file.liz                # verify, no output
lizard a -o out.liz file
lizard a --output-dir=dist file  # -> dist/file.liz
lizard list file.liz
lizard info --json file.liz
```

## Options

| Option | Meaning |
|---|---|
| `-10` … `-49` | compression level (see [Compression levels](Compression-levels)) |
| `-z`, `-d`, `-t` | compress, decompress, test (same as `a`, `x`, `t`) |
| `-o FILE` | exact output path; the value is a separate argument |
| `--output-dir=DIR` | put the derived name inside DIR |
| `-f`, `--force` | overwrite an existing output |
| `-c`, `--stdout`, `-` | stdout and stdin |
| `-m`, `-r` | multiple files, recursion |
| `-B1` … `-B7`, `-BD` | block size and linked blocks |
| `--no-frame-crc`, `--content-size`, `--[no-]sparse` | frame and file options |
| `--verify` / `--no-verify` | verify a compressed file before renaming it (default on) |
| `--clean-temps`, `--no-sync` | remove old temporaries; skip the fsyncs |
| `--max-output=SIZE`, `--max-memory=SIZE` | refuse to decode more than SIZE (K/M/G) |
| `--json` | `list`/`info`: one JSON object per line |
| `--color`, `--progress`, `--no-progress` | presentation (see below) |
| `-q`, `-qq`, `-v`, `-V`, `-h`, `-H` | verbosity, version, help |

Values take `=` or a space; the new options refuse a glued value. Upstream flags keep their syntax
(`-19`, `-B4D`, `-m`).

## Output names

- `a FILE` → `FILE.liz`; `x FILE.liz` → `FILE`.
- `a FILE OUT`, `x FILE OUT` and `-o OUT` write OUT (and `-o` also works with stdin).
- `--output-dir=DIR` puts the derived base name inside DIR.
- `-o` and `--output-dir` cannot be combined with each other or with `-m`.
- Writing over the input is refused even with `-f`, and also through a symbolic or hard link
  (device and inode on POSIX, file ID on Windows).

## stdin, stdout and pipes

With no input name, or with `-`, the input is stdin; with a stdin input and no output name, the
output is stdout. A named input always gets its derived name. Pipes have no durable writes;
`SIGPIPE` ends the run with status 141 where the system reports it.

```sh
tar -cf - dir | lizard -19 > dir.tar.liz
lizard -d < dir.tar.liz | tar -xf -
```

## File safety

- The output goes to `DST.tmp.<pid>` in the destination directory, flushed, fsynced and renamed
  into place (on Windows, `MoveFileEx` replaces only with `-f`). A failed decode removes the
  temporary; a kill leaves at most the temporary, never a truncated file under the final name.
- `a` decodes its temporary and compares it with the source before renaming it; `--no-verify`
  turns that off. With stdin as input, or with `--stdout`, there is nothing to re-read (stdout says
  so once on stderr).
- `--clean-temps` removes old `*.tmp.<pid>` files of the destination directory (older than an
  hour, and on POSIX whose process is gone).
- `-t` decodes in memory and creates, truncates or removes no file; `--rm` is ignored in test mode.
- Without `-f`, an existing output is not overwritten. The prompt is used only when stdin is a
  terminal; otherwise the file is refused without reading stdin.
- stdout, the null device, devices, FIFOs and symlinks are written directly, not through a
  temporary.

## Exit status

| Status | Meaning |
|---|---|
| 0 | success |
| 1 | one or more files failed |
| 2 | usage error |
| 3 | reserved for an internal bug; not used today |
| 44 | unrecognized header, including an empty input |
| 66 | decompression error, including a checksum mismatch |
| 30 | read error, for example a directory as input |
| 141 | SIGPIPE, where the system reports it |

The codes 44, 66 and 30 are historical and stay for scripts; the new commands use 0/1/2/3. With
`-m`, the run continues after a failure and exits 1 at the end.

## What `t` checks

The frame's content checksum (XXH32) when the frame carries one, and the decode; streams written
with `--no-frame-crc` have no checksum, so only the decode is checked. An empty file is rejected
(44): it is not a stream. `--max-output=SIZE` stops the decode before a block would take the
output past SIZE (exit 1); `--max-memory` is accepted as the same limit for the decoder's fixed
buffers.

## Presentation

Color and progress are automatic: they need a terminal on stderr, and `NO_COLOR` or `TERM=dumb`
turn the color off. On Windows the color needs a console with VT support (Windows 10+).
`--color=auto|always|never` and `--progress=auto|always|never` force a mode; `--json` turns the
progress off. `-q` hides warnings, `-qq` also errors.

## Reference

[`doc/CLI.md`](https://github.com/YadeWira/lizard-ex/blob/main/doc/CLI.md) is the complete
reference: every switch, the exit codes, what each command verifies and the temporary-file rules.
