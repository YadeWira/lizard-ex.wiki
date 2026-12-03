# Using lizard

```
lizard [arg] [input] [output]
```

The tool is zstd-style: options first, then the input and (optionally) the output. With a named
input and no output, it derives the name: `file` → `file.liz`, and `-d file.liz` → `file`. Use
`-c` or `-` to read or write a pipe.

## Flags

| Flag | Meaning |
|---|---|
| `-10` … `-49` | compression level; the tens digit picks the method, the units the effort ([levels](Compression-levels)) |
| `-z` | force compression (default, but explicit) |
| `-d` | decompression (the default when the input ends in `.liz`) |
| `-t` | test integrity: decode in memory, write nothing |
| `-m` | multiple input files, one derived output each |
| `-r` | recurse into directories (implies `-m`) |
| `-f` | overwrite an existing output |
| `--rm` | remove the source file after a successful operation (ignored by `-t`) |
| `-c` | write to stdout, even to a console |
| `-B1` … `-B7` | maximum block size: 128 KB, 256 KB, 1 MB, 4 MB (default), 16 MB, 64 MB, 256 MB |
| `-BD` | linked blocks (better ratio, slightly slower decode) |
| `--no-frame-crc` | do not store the content checksum |
| `--content-size` | store the original size in the frame |
| `--[no-]sparse` | sparse output for zero runs (default on for files, off for stdout) |
| `-v` | more verbose; repeat for more |
| `-q` | fewer messages; twice for errors only |
| `-V` | version |
| `-h` / `-H` | short / long help |

## Examples

```sh
lizard -19 file                 # -> file.liz
lizard -d file.liz              # -> file
lizard -t file.liz              # verify, no output file
lizard -19 -m *.txt             # one .liz per file
lizard -r -19 dir               # recurse
lizard -19 -c file | ssh host 'cat > file.liz'
lizard -d -c file.liz | less
```

Pipes read stdin and write stdout when no names are given:

```sh
tar -cf - dir | lizard -19 > dir.tar.liz
lizard -d < dir.tar.liz | tar -xf -
```

## File safety

- A named input always gets its derived output name; a redirected stdout no longer receives the
  stream unless `-c` is passed.
- Writing over the input is refused, even with `-f`, and also when the output reaches the input
  through a symbolic link or a hard link. The check compares device and inode on POSIX and the file
  ID on Windows.
- `-t` decodes in memory and creates, truncates or removes no file; `--rm` is ignored in test mode.
- Without `-f`, an existing output is not overwritten. The tool asks on stdin; a non-interactive
  invocation reads EOF, treats it as "no", and reports the file as not written. Pass `-f` in
  scripts that are allowed to replace the output.
- The output is written to its final name as it is produced. Atomic replacement (temporary file,
  fsync, rename) is planned with the CLI update; a kill during a write can still leave a truncated
  `.liz`. `-t` before trusting an archive is the workaround.

## Exit status

| Status | Meaning |
|---|---|
| 0 | success |
| 1 | a file could not be processed (missing input, refusal to overwrite, bad usage in some paths) |
| N | with `-m`, the number of files that failed (so two missing inputs exit 2) |
| 44 | unrecognized header (not a Lizard stream) |
| 66 | decompression error, including a checksum mismatch |
| 30 | read error, for example a directory as input |

The numeric codes are the historical Lizard ones and are kept for scripts. The c-ex common codes
(0/1/2/3, with 2 for usage) are planned for the CLI update and will be documented here when they
land.

## Memory

The tool streams: it reads one block, compresses or decompresses it, and writes it, so memory is
bounded by the block size (`-B#`) and the working state, not by the file size. The decoder's
internal buffers are fixed; `--content-size` only records the original size in the frame.
