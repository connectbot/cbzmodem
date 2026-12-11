//[ConnectBot Z-Modem Library](../../../index.md)/[org.connectbot.zmodemlib](../index.md)/[Session](index.md)

# Session

[jvm]\
class [Session](index.md)(output: suspend ([ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), receive: suspend ([Metadata](../-metadata/index.md)) -&gt; [Download](../-download/index.md)?, progress: ([Progress](../-progress/index.md)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html) = {}, maxRetries: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.DEFAULT_RETRIES, initialWindowBytes: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.INITIAL_WINDOW_BYTES, maxWindowBytes: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.DEFAULT_MAX_WINDOW_BYTES)

Single-owner incremental session. Invoke [accept](accept.md), [timeout](timeout.md), and [cancel](cancel.md) serially. Callbacks may suspend and must execute off the UI thread. Output must finish its write before returning. The consumer supplies response timers, selection deadlines, and stream ownership.

## Constructors

| | |
|---|---|
| [Session](-session.md) | [jvm]<br>constructor(output: suspend ([ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html), receive: suspend ([Metadata](../-metadata/index.md)) -&gt; [Download](../-download/index.md)?, progress: ([Progress](../-progress/index.md)) -&gt; [Unit](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-unit/index.html) = {}, maxRetries: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.DEFAULT_RETRIES, initialWindowBytes: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.INITIAL_WINDOW_BYTES, maxWindowBytes: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.DEFAULT_MAX_WINDOW_BYTES) |

## Properties

| Name | Summary |
|---|---|
| [awaitingFinishConfirmation](awaiting-finish-confirmation.md) | [jvm]<br>val [awaitingFinishConfirmation](awaiting-finish-confirmation.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)<br>All files are committed and the receiver has acknowledged ZFIN. Only the sender's final OO remains; callers may use a short grace period before [timeout](timeout.md). |
| [done](done.md) | [jvm]<br>val [done](done.md): [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) |
| [failure](failure.md) | [jvm]<br>var [failure](failure.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html)? |

## Functions

| Name | Summary |
|---|---|
| [accept](accept.md) | [jvm]<br>suspend fun [accept](accept.md)(bytes: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)): [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)<br>Returns terminal bytes following a completed transfer. Transfer input is never returned. |
| [cancel](cancel.md) | [jvm]<br>suspend fun [cancel](cancel.md)(reason: [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) = &quot;Cancelled&quot;, notify: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html) = true) |
| [start](start.md) | [jvm]<br>suspend fun [start](start.md)(request: [Header](../-header/index.md), files: [List](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/-list/index.html)&lt;[Upload](../-upload/index.md)&gt; = emptyList()) |
| [timeout](timeout.md) | [jvm]<br>suspend fun [timeout](timeout.md)()<br>Retransmits pending data, or completes a received batch whose final OO was lost. |