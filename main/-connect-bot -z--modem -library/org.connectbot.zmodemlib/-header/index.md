//[ConnectBot Z-Modem Library](../../../index.md)/[org.connectbot.zmodemlib](../index.md)/[Header](index.md)

# Header

[jvm]\
data class [Header](index.md)(val type: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), val position: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 0)

Decoded classic Z-Modem header. Position is unsigned and little endian on the wire.

## Constructors

| | |
|---|---|
| [Header](-header.md) | [jvm]<br>constructor(type: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), position: [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) = 0) |

## Properties

| Name | Summary |
|---|---|
| [position](position.md) | [jvm]<br>val [position](position.md): [Long](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-long/index.html) |
| [type](type.md) | [jvm]<br>val [type](type.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |