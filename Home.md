**lizard-ex** is the maintenance line of [Lizard](https://github.com/inikep/lizard), the compressor with very fast decompression.

The code base is Lizard 2.1, with its API, its block and frame formats and its compression levels **unchanged**: a stream written here decodes with Lizard 2.1, and since 2.2.2 the compressed output is byte-identical release to release.

```sh
make                       # lib/liblizard.{a,so} and programs/lizard
make test-fast             # bounded regression suite, a few minutes
programs/lizard -29 file   # compress to file.liz
programs/lizard -d file.liz
```

## What this line adds

- **A matrix that is actually run on every push.** Linux x86_64 (gcc, clang, `-Werror`, `-Wconversion`, ASan, UBSan), Linux i386, Linux arm64 on a native runner, Windows x86 and x86_64 built with mingw-w64 and executed on a Windows runner, macOS arm64.
- **A portability guarantee that is checked.** Every stream must decode with every build, and builds that share a pointer width must produce identical bytes (`make test-interop`).
- **Fuzzing.** Arbitrary and corrupted bytes go to the decoders under ASan and UBSan (`make test-fuzz`). It found a read past the input in the LIZv1 literal copy in its first minute; fixed in 2.2.1.
- **Fixes** for what the matrix and the fuzzers find, listed in [NEWS](https://github.com/YadeWira/lizard-ex/blob/main/NEWS).
- **Release binaries** for six targets, reproducible from the tag, with `SHA256SUMS`, each checked before it is attached.

## Pages

- [Getting started](Getting-Started) — build it, run it, use it from C in five minutes.
- [Compression levels](Compression-Levels) — the four methods, what to pick, and the speeds measured in this line.
- [Library API](Library-API) — the block API, the frame API and the streaming ones.
- [Compatibility](Compatibility) — what "drop-in" means here, what is checked, and what this line deliberately does not do.
- [Building](Building) — every platform, and why Windows needs no Visual Studio.
- [Testing](Testing) — the suites, what each one covers and how to run them.
- [Performance](Performance) — what this line gained, and what was measured and rejected.
- [Maintenance](Maintenance) — what is stable, what runs on every push and every night, and how a release is made.
- [Author benchmarks 2025](Author-Benchmarks-2025) — the run that led the original author to declare Lizard obsolete, as he wrote it.

## Releases

Binaries for Linux (x86_64, i386, arm64), Windows (x86, x64) and macOS (arm64) are attached to each [release](https://github.com/YadeWira/lizard-ex/releases), with `SHA256SUMS`. The archives are reproducible from the tag, and the Windows ones are built with mingw-w64: Visual Studio is not supported since 2.3.0.

## The original author's note

Lizard was written by Przemyslaw Skibinski (inikep), who in 2025 published benchmarks showing that LZ4 and zstd had caught up: "Lizard [is] outdated and effectively obsolete". That is accurate for the algorithm. This line does not try to change the algorithm or its tuning; it keeps the format readable, the code buildable and the behaviour portable for the data and the programs that already use it. If you are choosing a compressor today, read [that note](https://github.com/inikep/lizard#2025-update) and use zstd.
