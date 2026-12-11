//[ConnectBot Z-Modem Library](../../../index.md)/[org.connectbot.zmodemlib](../index.md)/[Framing](index.md)

# Framing

[jvm]\
object [Framing](index.md)

Bounded incremental wire codec. The caller retains bytes until a complete frame is available.

## Types

| Name | Summary |
|---|---|
| [Packet](-packet/index.md) | [jvm]<br>data class [Packet](-packet/index.md)(val bytes: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html), val end: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), val consumed: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)) |
| [ParsedHeader](-parsed-header/index.md) | [jvm]<br>data class [ParsedHeader](-parsed-header/index.md)(val header: [Header](../-header/index.md), val consumed: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html), val crc32: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html)) |

## Properties

| Name | Summary |
|---|---|
| [ZACK](-z-a-c-k.md) | [jvm]<br>const val [ZACK](-z-a-c-k.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 3<br>Acknowledge a position or initialization. |
| [ZCRCE](-z-c-r-c-e.md) | [jvm]<br>const val [ZCRCE](-z-c-r-c-e.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 104<br>End this data frame without acknowledgment. |
| [ZCRCG](-z-c-r-c-g.md) | [jvm]<br>const val [ZCRCG](-z-c-r-c-g.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 105<br>Continue streaming without acknowledgment. |
| [ZCRCQ](-z-c-r-c-q.md) | [jvm]<br>const val [ZCRCQ](-z-c-r-c-q.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 106<br>Continue streaming and request acknowledgment. |
| [ZCRCW](-z-c-r-c-w.md) | [jvm]<br>const val [ZCRCW](-z-c-r-c-w.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 107<br>End this data frame and wait for acknowledgment. |
| [ZDATA](-z-d-a-t-a.md) | [jvm]<br>const val [ZDATA](-z-d-a-t-a.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 10<br>File data follows. |
| [ZEOF](-z-e-o-f.md) | [jvm]<br>const val [ZEOF](-z-e-o-f.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 11<br>End of file at this position. |
| [ZFILE](-z-f-i-l-e.md) | [jvm]<br>const val [ZFILE](-z-f-i-l-e.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 4<br>File metadata follows. |
| [ZFIN](-z-f-i-n.md) | [jvm]<br>const val [ZFIN](-z-f-i-n.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 8<br>Finish the session. |
| [ZNAK](-z-n-a-k.md) | [jvm]<br>const val [ZNAK](-z-n-a-k.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 6<br>Retransmit the previous frame. |
| [ZRINIT](-z-r-i-n-i-t.md) | [jvm]<br>const val [ZRINIT](-z-r-i-n-i-t.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 1<br>Receiver capabilities and buffer size. |
| [ZRPOS](-z-r-p-o-s.md) | [jvm]<br>const val [ZRPOS](-z-r-p-o-s.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 9<br>Resume or retransmit from this position. |
| [ZRQINIT](-z-r-q-i-n-i-t.md) | [jvm]<br>const val [ZRQINIT](-z-r-q-i-n-i-t.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 0<br>Request receiver initialization. |
| [ZSINIT](-z-s-i-n-i-t.md) | [jvm]<br>const val [ZSINIT](-z-s-i-n-i-t.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 2<br>Sender initialization; attention string follows. |
| [ZSKIP](-z-s-k-i-p.md) | [jvm]<br>const val [ZSKIP](-z-s-k-i-p.md): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = 5<br>Skip the current file. |

## Functions

| Name | Summary |
|---|---|
| [cancelSequence](cancel-sequence.md) | [jvm]<br>fun [cancelSequence](cancel-sequence.md)(): [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)<br>Standard abort sequence: eight CAN bytes followed by ten backspaces. |
| [crc16](crc16.md) | [jvm]<br>fun [crc16](crc16.md)(bytes: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)): [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) |
| [header](header.md) | [jvm]<br>fun [header](header.md)(value: [Header](../-header/index.md)): [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html) |
| [packet](packet.md) | [jvm]<br>fun [packet](packet.md)(bytes: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html), end: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html)): [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html) |
| [parseHeader](parse-header.md) | [jvm]<br>fun [parseHeader](parse-header.md)(input: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html)): [Framing.ParsedHeader](-parsed-header/index.md)? |
| [parsePacket](parse-packet.md) | [jvm]<br>fun [parsePacket](parse-packet.md)(input: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html), crc32: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), maxBytes: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.MAX_PACKET_BYTES): [Framing.Packet](-packet/index.md)? |