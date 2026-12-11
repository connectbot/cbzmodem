//[ConnectBot Z-Modem Library](../../../index.md)/[org.connectbot.zmodemlib](../index.md)/[Detector](index.md)

# Detector

[jvm]\
class [Detector](index.md)

Holds only a possible initial header, never arbitrary terminal output. One owner per stream.

## Constructors

| | |
|---|---|
| [Detector](-detector.md) | [jvm]<br>constructor() |

## Types

| Name | Summary |
|---|---|
| [Result](-result/index.md) | [jvm]<br>data class [Result](-result/index.md)(val terminal: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html), val request: [Header](../-header/index.md)?, val remainder: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)) |

## Functions

| Name | Summary |
|---|---|
| [accept](accept.md) | [jvm]<br>fun [accept](accept.md)(bytes: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)): [Detector.Result](-result/index.md) |
| [finish](finish.md) | [jvm]<br>fun [finish](finish.md)(): [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html) |