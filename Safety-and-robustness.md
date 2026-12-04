# Safety and robustness

## Fuzzing

`make test-fuzz` builds a libFuzzer harness for the decoders with AddressSanitizer and
UndefinedBehaviorSanitizer. It is seeded with valid streams of every compression method, at every
block-size setting, including block streams, and then fed arbitrary and corrupted bytes: whole,
one byte at a time, and in chunks that follow the decoder's own hint.

It found, in the first minutes of each run:

| Version | Finding |
|---|---|
| 2.2.1 | the LIZv1 literal copy read up to 15 bytes past the end of the input |
| 2.3.1 | a corrupt stream length could point the literals stream past the input |
| 2.3.3 | a match-length extension at the very end of the literal stream read past it |

CI runs the fuzzer for two minutes on every push, and a nightly job runs it for fifteen minutes
with the corpus carried over from the previous night. A finding fails the job and the reproducer is
kept as an artifact.

## Sanitizers and static checks

Every push builds and runs the test suite under:

- AddressSanitizer + UndefinedBehaviorSanitizer (gcc),
- UndefinedBehaviorSanitizer with `-fno-sanitize-recover=all` (clang),
- valgrind memcheck on the bounded paths,
- a poisoned-heap run: the same input at every level with a zeroed heap and with
  `MALLOC_PERTURB_` set must produce identical output,
- `-Werror` with gcc and clang, and `-Wconversion` with clang.

The decoders are written to reject damaged input rather than trust it. `Lizard_decompress_safe()`
returns a negative value on a damaged stream and never writes past the caller's output capacity.

## Corrupt and truncated input

- The block and frame decoders validate every length and offset against the input and the output
  buffer before using it. In the frame format, the XXH32 content checksum is on by default and a
  mismatch is an error.
- `--no-frame-crc` removes the checksum; a stream written that way can be corrupted without being
  noticed. The checksum detects accidental damage, not tampering: it is not a MAC.
- `lizard -t` decodes and verifies in memory and writes no file.
- The command line tool refuses to write over its own input, directly or through a symlink or a
  hard link, even with `-f`.

## Writes and interruption

A named input always gets its derived output name, `-t` touches nothing, and `--rm` is ignored in
test mode. The output is written to `DST.tmp.<pid>` in the destination directory, flushed, fsynced
and renamed into place (on Windows, `MoveFileEx` replaces only with `-f`); a failed decode removes
the temporary, and a kill leaves at most the temporary, never a truncated file under the final
name. `a` also decodes its temporary and compares it with the source before renaming it
(`--no-verify` turns that off); with stdin as input, or with `--stdout`, there is nothing to
re-read. `--clean-temps` removes old temporaries of the destination directory (older than an hour,
and on POSIX whose pid is gone). The source file is never modified.

## What it does not do

- It does not repair damaged streams or recover partial data.
- It does not authenticate data; there is no signature or MAC in the format.
- It does not encrypt anything.
- It does not protect against a malicious file that is a valid stream for a different purpose;
  the format has no type or media metadata.

## Reporting a bug

Open an issue at <https://github.com/YadeWira/lizard-ex/issues> with the version (`lizard -V`),
platform, compiler, the command line and the smallest input that reproduces it. For a decoder
problem, a compressed stream that is a few bytes long is ideal; for a build problem, the exact
`make` command and compiler version. The [FAQ](FAQ) has the same information in one paragraph.
