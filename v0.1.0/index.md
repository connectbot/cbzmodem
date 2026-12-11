//[ConnectBot Z-Modem Library](index.md)

# ConnectBot Z-Modem Library

## Packages

| Name |
|---|
| [org.connectbot.zmodemlib](-connect-bot -z--modem -library/org.connectbot.zmodemlib/index.md) |

<!-- BEGIN DOCS API CHANGES -->
## New and changed APIs

First release; public APIs listed below.

### Z-Modem

#### org.connectbot.zmodemlib.Detector

- Added: [constructor()](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/-detector.html)

- Added: [fun accept(bytes: ByteArray): Detector.Result](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/accept.html)

- Added: [fun finish(): ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/finish.html)

- Added: [class Detector](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/index.html)

#### org.connectbot.zmodemlib.Detector.Result

- Added: [constructor(terminal: ByteArray, request: Header?, remainder: ByteArray)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/-result/-result.html)

- Added: [val remainder: ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/-result/remainder.html)

- Added: [val request: Header?](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/-result/request.html)

- Added: [val terminal: ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/-result/terminal.html)

- Added: [data class Result(val terminal: ByteArray, val request: Header?, val remainder: ByteArray)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-detector/-result/index.html)

#### org.connectbot.zmodemlib.Download

- Added: [abstract suspend fun abort()](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-download/abort.html)

- Added: [abstract suspend fun complete()](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-download/complete.html)

- Added: [abstract suspend fun write(bytes: ByteArray)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-download/write.html)

- Added: [interface Download](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-download/index.html)

#### org.connectbot.zmodemlib.Framing

- Added: [fun cancelSequence(): ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/cancel-sequence.html)

- Added: [fun crc16(bytes: ByteArray): Int](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/crc16.html)

- Added: [fun header(value: Header): ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/header.html)

- Added: [fun packet(bytes: ByteArray, end: Int): ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/packet.html)

- Added: [fun parseHeader(input: ByteArray): Framing.ParsedHeader?](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/parse-header.html)

- Added: [fun parsePacket(input: ByteArray, crc32: Boolean, maxBytes: Int = TransferLimits.MAX_PACKET_BYTES): Framing.Packet?](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/parse-packet.html)

- Added: [const val ZACK: Int = 3](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-a-c-k.html)

- Added: [const val ZCRCE: Int = 104](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-c-r-c-e.html)

- Added: [const val ZCRCG: Int = 105](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-c-r-c-g.html)

- Added: [const val ZCRCQ: Int = 106](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-c-r-c-q.html)

- Added: [const val ZCRCW: Int = 107](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-c-r-c-w.html)

- Added: [const val ZDATA: Int = 10](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-d-a-t-a.html)

- Added: [const val ZEOF: Int = 11](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-e-o-f.html)

- Added: [const val ZFILE: Int = 4](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-f-i-l-e.html)

- Added: [const val ZFIN: Int = 8](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-f-i-n.html)

- Added: [const val ZNAK: Int = 6](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-n-a-k.html)

- Added: [const val ZRINIT: Int = 1](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-r-i-n-i-t.html)

- Added: [const val ZRPOS: Int = 9](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-r-p-o-s.html)

- Added: [const val ZRQINIT: Int = 0](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-r-q-i-n-i-t.html)

- Added: [const val ZSINIT: Int = 2](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-s-i-n-i-t.html)

- Added: [const val ZSKIP: Int = 5](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-z-s-k-i-p.html)

- Added: [object Framing](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/index.html)

#### org.connectbot.zmodemlib.Framing.Packet

- Added: [constructor(bytes: ByteArray, end: Int, consumed: Int)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-packet/-packet.html)

- Added: [val bytes: ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-packet/bytes.html)

- Added: [val consumed: Int](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-packet/consumed.html)

- Added: [val end: Int](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-packet/end.html)

- Added: [data class Packet(val bytes: ByteArray, val end: Int, val consumed: Int)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-packet/index.html)

#### org.connectbot.zmodemlib.Framing.ParsedHeader

- Added: [constructor(header: Header, consumed: Int, crc32: Boolean)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-parsed-header/-parsed-header.html)

- Added: [val consumed: Int](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-parsed-header/consumed.html)

- Added: [val crc32: Boolean](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-parsed-header/crc32.html)

- Added: [val header: Header](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-parsed-header/header.html)

- Added: [data class ParsedHeader(val header: Header, val consumed: Int, val crc32: Boolean)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-framing/-parsed-header/index.html)

#### org.connectbot.zmodemlib.Header

- Added: [constructor(type: Int, position: Long = 0)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-header/-header.html)

- Added: [val position: Long](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-header/position.html)

- Added: [val type: Int](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-header/type.html)

- Added: [data class Header(val type: Int, val position: Long = 0)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-header/index.html)

#### org.connectbot.zmodemlib.Metadata

- Added: [constructor(name: String, size: Long?)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-metadata/-metadata.html)

- Added: [val name: String](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-metadata/name.html)

- Added: [val size: Long?](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-metadata/size.html)

- Added: [data class Metadata(val name: String, val size: Long?)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-metadata/index.html)

#### org.connectbot.zmodemlib.Progress

- Added: [constructor(name: String, bytes: Long, total: Long?)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-progress/-progress.html)

- Added: [val bytes: Long](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-progress/bytes.html)

- Added: [val name: String](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-progress/name.html)

- Added: [val total: Long?](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-progress/total.html)

- Added: [data class Progress(val name: String, val bytes: Long, val total: Long?)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-progress/index.html)

#### org.connectbot.zmodemlib.Session

- Added: [constructor(output: suspend (ByteArray) -> Unit, receive: suspend (Metadata) -> Download?, progress: (Progress) -> Unit = {}, maxRetries: Int = TransferLimits.DEFAULT_RETRIES, initialWindowBytes: Int = TransferLimits.INITIAL_WINDOW_BYTES, maxWindowBytes: Int = TransferLimits.DEFAULT_MAX_WINDOW_BYTES)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-session/-session.html)

- Added: [suspend fun accept(bytes: ByteArray): ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-session/accept.html)

- Added: [suspend fun cancel(reason: String = "Cancelled", notify: Boolean = true)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-session/cancel.html)

- Added: [suspend fun start(request: Header, files: List<Upload> = emptyList())](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-session/start.html)

- Added: [suspend fun timeout()](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-session/timeout.html)

- Added: [val done: Boolean](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-session/done.html)

- Added: [var failure: String?](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-session/failure.html)

- Added: [class Session(output: suspend (ByteArray) -> Unit, receive: suspend (Metadata) -> Download?, progress: (Progress) -> Unit = {}, maxRetries: Int = TransferLimits.DEFAULT_RETRIES, initialWindowBytes: Int = TransferLimits.INITIAL_WINDOW_BYTES, maxWindowBytes: Int = TransferLimits.DEFAULT_MAX_WINDOW_BYTES)](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-session/index.html)

#### org.connectbot.zmodemlib.Upload

- Added: [abstract suspend fun read(offset: Long, length: Int): ByteArray](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-upload/read.html)

- Added: [abstract val name: String](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-upload/name.html)

- Added: [abstract val size: Long](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-upload/size.html)

- Added: [interface Upload](-connect-bot%20-z--modem%20-library/org.connectbot.zmodemlib/-upload/index.html)
<!-- END DOCS API CHANGES -->
