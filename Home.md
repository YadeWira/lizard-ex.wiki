**lizard-ex** is the maintenance line of [Lizard](https://github.com/inikep/lizard), the compressor with very fast decompression.

The code base is Lizard 2.1, with its API and its block and frame formats **unchanged**. What this line adds is everything a library needs to stay usable: a build and test matrix that is actually run, a portability guarantee that is checked instead of assumed, and fixes for the defects that matrix finds.

```sh
make                       # lib/liblizard.{a,so} and programs/lizard
make test-fast             # bounded regression suite, a few minutes
programs/lizard -29 file   # compress to file.liz
programs/lizard -d file.liz
```

## Pages

- [Getting started](Getting-Started) — build it, run it, use it from C in five minutes.
- [Compression levels](Compression-Levels) — the four methods and what to pick.
- [Library API](Library-API) — the block API, the frame API and the streaming ones.
- [Compatibility](Compatibility) — what "drop-in" means here, and what is checked.
- [Building](Building) — every platform, and why Windows needs no Visual Studio.
- [Testing](Testing) — the suites, what each one covers and how to run them.

## Releases

Binaries for Linux (x86_64, i386, arm64), Windows (x86, x64) and macOS (arm64) are attached to each [release](https://github.com/YadeWira/lizard-ex/releases), with `SHA256SUMS`. The archives are reproducible from the tag.

## The original author's note

Lizard was written by Przemyslaw Skibinski (inikep), who in 2025 published benchmarks showing that LZ4 and zstd had caught up: "Lizard [is] outdated and effectively obsolete". That is accurate for the algorithm. This line does not try to change the algorithm or its tuning; it keeps the format readable, the code buildable and the behaviour portable for the data and the programs that already use it. If you are choosing a compressor today, read [that note](https://github.com/inikep/lizard#2025-update) and use zstd.
