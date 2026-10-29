Maintenance
=====

What this line promises, and how it keeps the promise.  If you are wondering
whether a change belongs here, this page is the answer.

## What is stable

- **The block format and the frame format**, byte for byte, at every level.
- **The API**: same headers, same functions, same error behaviour, same
  `liblizard` major version.
- **The compression levels**: `-10` … `-49` keep their meaning and their
  tuning.
- **The compressed output**: since 2.2.2, byte-identical release to release.
  A stream written by any release is readable by every later one, and by
  Lizard 2.1.

## What runs on every push

Sixteen jobs, roughly twelve minutes: gcc and clang with `-Werror`, `clang
-Wconversion`, UBSan, ASan+UBSan, Linux i386, Linux arm64 on a native runner,
macOS arm64, Windows x86 and x64 built with mingw-w64 and executed on a Windows
runner, the interoperability matrix, valgrind, the poisoned-heap run and two
minutes of decoder fuzzing.  See [Testing](Testing).

## What runs every night

Fifteen minutes of decoder fuzzing with the corpus carried over from the
previous night, so each run starts where the last one ended.  It found the
licence-to-read past the end of the input in 2.3.1 during a two-minute run, so
the long one is not decoration.  A finding fails the job and the reproducer is
kept as an artifact.

## How a release is made

1. Bump `LIZARD_VERSION_*` in `lib/lizard_compress.h`, add the entry at the
   top of `NEWS`, and update the `Latest release` line in the README (it is
   text, not a badge: a badge that fails to load leaves a bare link).
   `make-release.sh` refuses to package if the header, `NEWS`, the README and
   the requested version do not agree.
2. `./make-release.sh` builds the tree, round-trips one level of each
   compression method, runs the bounded suite, and writes a source tarball
   containing only files under version control, reproducible from the tag.
3. `git tag v<x.y.z> && git push origin v<x.y.z>`, then publish a GitHub
   release.  The release workflow builds the six binaries, checks each one with
   `tests/test_binary.sh` (234 command line checks) before attaching it, and
   uploads them with `SHA256SUMS`.
4. Patch releases for fixes, minor releases for behaviour changes (2.3.0 was
   dropping Visual Studio).  Breaking the format is not on the table for 2.x.

## What gets merged

- A fix, with a test that fails before it and passes after.
- Build, CI or packaging work that makes the matrix stronger.
- Documentation that is true.

What does not: format changes, a retune of a level without evidence on more
than one corpus (the `searchDepth` experiment improved Silesia by 4 % and
documents by 0.3 %, which is overfitting), and another Windows toolchain (see
[Building](Building)).

## Known non-goals

- Competing with LZ4 or zstd on speed or ratio.  The algorithm is what it is;
  see [Performance](Performance) for the measurements that say so.
- Reading data written by a hypothetical future format.  New versions read old
  data, never the other way round.
