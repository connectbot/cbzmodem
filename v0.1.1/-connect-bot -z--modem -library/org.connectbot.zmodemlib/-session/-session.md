//[ConnectBot Z-Modem Library](../../../index.md)/[org.connectbot.zmodemlib](../index.md)/[Session](index.md)/[Session](-session.md)

# Session

[jvm]\
constructor(output: suspend ([ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), receive: suspend ([Metadata](../-metadata/index.md)) -&gt; [Download](../-download/index.md)?, progress: ([Progress](../-progress/index.md)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html) = {}, maxRetries: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.DEFAULT_RETRIES, initialWindowBytes: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.INITIAL_WINDOW_BYTES, maxWindowBytes: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.DEFAULT_MAX_WINDOW_BYTES)