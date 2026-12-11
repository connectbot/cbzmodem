//[ConnectBot Z-Modem Library](../../../index.md)/[org.connectbot.zmodemlib](../index.md)/[Upload](index.md)

# Upload

[jvm]\
interface [Upload](index.md)

Metadata and a seekable source supplied by the consumer. No filesystem policy is imposed.

## Properties

| Name | Summary |
|---|---|
| [name](name.md) | [jvm]<br>abstract val [name](name.md): [String](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-string/index.html) |
| [size](size.md) | [jvm]<br>abstract val [size](size.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) |

## Functions

| Name | Summary |
|---|---|
| [read](read.md) | [jvm]<br>abstract suspend fun [read](read.md)(offset: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html), length: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)): [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html) |