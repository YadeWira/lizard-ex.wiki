# Library API

There are two APIs. The **block API** compresses a buffer into a buffer and returns raw compressed
data with no header: the caller has to know the decompressed size. The **frame API** writes a
self-describing stream (magic, block headers, checksums, end mark), and that is what the `lizard`
program uses.

Headers are in `lib/` and installed by `make install`; link with `-llizard`, or use
`pkg-config lizard`.

## Block API

```c
#include "lizard_compress.h"
#include "lizard_decompress.h"

int Lizard_compressBound(int inputSize);
int Lizard_compress(const char* src, char* dst, int srcSize, int maxDstSize, int level);
int Lizard_decompress_safe(const char* src, char* dst, int compressedSize, int maxDstSize);
```

`Lizard_compress` returns the compressed size, or 0 if `maxDstSize` is not enough — size the buffer
with `Lizard_compressBound`. `Lizard_decompress_safe` returns the decompressed size, or a
**negative value** if the stream is damaged or would not fit; it never writes past `maxDstSize` and
never reads past `compressedSize`.

```c
int bound = Lizard_compressBound(n);
char* c = malloc(bound);
int csize = Lizard_compress(src, c, n, bound, 20);
int dsize = Lizard_decompress_safe(c, out, csize, outCapacity);
if (dsize < 0) { /* damaged input, or outCapacity too small */ }
```

Variants: `Lizard_decompress_safe_partial` stops after a target output size;
`Lizard_sizeofState` and `Lizard_compress_extState` keep the (large) match-finder state in memory
you own.

## Frame API

```c
#include "lizard_frame.h"

size_t LizardF_compressFrame(void* dst, size_t dstMaxSize,
                             const void* src, size_t srcSize,
                             const LizardF_preferences_t* prefs);
size_t LizardF_decompress(void* dctx, void* dst, size_t* dstSizePtr,
                          const void* src, size_t* srcSizePtr,
                          const LizardF_decompressOptions_t* opts);
```

The one-shot compressor writes a complete frame. The decompressor is a state machine: it consumes
what it can and returns a hint of how many more input bytes it wants, which is why it takes
`srcSizePtr`/`dstSizePtr` by pointer and why feeding it in pieces is supported, tested and fuzzed.

Errors are `size_t` codes: test with `LizardF_isError()` and print with
`LizardF_getErrorName()`.

```c
LizardF_decompressionContext_t dctx;
LizardF_createDecompressionContext(&dctx, LIZARDF_VERSION);
size_t inSize = n, outSize = outCapacity;
size_t hint = LizardF_decompress(dctx, out, &outSize, in, &inSize, NULL);
if (LizardF_isError(hint)) fprintf(stderr, "%s\n", LizardF_getErrorName(hint));
```

## Streaming with a dictionary

For data that arrives in chunks, `Lizard_createStream` / `Lizard_compress_continue` /
`Lizard_loadDict` keep the match-finder state between calls, and `Lizard_setStreamDecode` /
`Lizard_decompress_safe_continue` do the same on the decoding side. Both take a dictionary so a
chunk can reference the previous one.

## Threads and errors

Every context is independent; the API has no global mutable state. Compress or decompress
different buffers from different threads freely, but do not use one context from two threads at
once. The encoder is single-threaded: there is no thread-count option and the output does not
depend on the environment.
