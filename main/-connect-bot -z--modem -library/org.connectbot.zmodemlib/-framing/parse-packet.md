//[ConnectBot Z-Modem Library](../../../index.md)/[org.connectbot.zmodemlib](../index.md)/[Framing](index.md)/[parsePacket](parse-packet.md)

# parsePacket

[jvm]\
fun [parsePacket](parse-packet.md)(input: [ByteArray](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-byte-array/index.html), crc32: [Boolean](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-boolean/index.html), maxBytes: [Int](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-int/index.html) = TransferLimits.MAX_PACKET_BYTES): [Framing.Packet](-packet/index.md)?