# Chapter 8 — I/O Deep Dive

Reading and writing bytes is easy. Reading and writing *messages* is hard. In
this chapter we'll master `AsyncRead`, `AsyncWrite`, framing, and the `bytes`
crate—the foundation for every protocol implementation.

## `AsyncRead` and `AsyncWrite`

These are the core traits from `tokio::io`:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};
use tokio::io::{AsyncRead, AsyncWrite, ReadBuf};

// Simplified AsyncRead trait
trait AsyncRead {
    fn poll_read(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &mut ReadBuf<'_>,
    ) -> Poll<io::Result<()>>;
}

// Simplified AsyncWrite trait
trait AsyncWrite {
    fn poll_write(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &[u8],
    ) -> Poll<io::Result<usize>>;

    fn poll_flush(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<io::Result<()>>;

    fn poll_shutdown(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<io::Result<()>>;
}
```

These are **low-level**—they use `poll_*` methods and `Pin`. You typically
don't call them directly. Instead, you use the extension traits.

### `AsyncReadExt` convenience methods

```rust
use tokio::io::AsyncReadExt;

// Read up to buf.len() bytes
let n = stream.read(&mut buf).await?;

// Read exactly buf.len() bytes (or EOF)
stream.read_exact(&mut buf).await?;

// Read until a byte is found
let mut buf = Vec::new();
stream.read_to_end(&mut buf).await?;
stream.read_to_string(&mut buf).await?;
```

### `AsyncWriteExt` convenience methods

```rust
use tokio::io::AsyncWriteExt;

// Write the entire buffer
stream.write_all(&buf).await?;

// Write and flush
stream.write(&buf).await?;  // may not flush
stream.flush().await?;

// Shutdown the write side (send FIN on TCP)
stream.shutdown().await?;
```

## `io::copy`, `io::split`

```rust
// Copy from reader to writer until EOF
tokio::io::copy(&mut reader, &mut writer).await?;

// Split a stream into independent read/write halves
let (reader, writer) = stream.into_split();
```

- `copy` uses an internal 8 KiB buffer by default. Use `tokio::io::copy_buf`
  for custom buffers.
- `split` returns `OwnedReadHalf` and `OwnedWriteHalf`, which can be moved to
  different tasks.

## `BufReader` and `BufWriter`

Reading one byte at a time is slow because of syscall overhead. `BufReader`
adds an in-memory buffer:

```rust
use tokio::io::BufReader;

let mut reader = BufReader::new(stream);
let mut line = String::new();

// read_line reads into the buffer, then returns bytes until newline
reader.read_line(&mut line).await?;
```

`BufWriter` batches writes:

```rust
use tokio::io::BufWriter;

let mut writer = BufWriter::new(stream);
writer.write_all(b"hello").await?;     // buffered, not sent yet
writer.write_all(b" world\n").await?; // still buffered
writer.flush().await?;                 // now sent
```

> **Important:** `BufWriter::flush()` is required! Otherwise data stays in the
> buffer. Dropping the `BufWriter` also flushes, but errors are silently
> swallowed on drop—always flush explicitly.

## Framing: from bytes to messages

Network protocols don't send "messages." They send bytes. If you write:

```
writer.write_all(b"hello").await?;
writer.write_all(b"world").await?;
```

The reader might receive:
- `"helloworld"` (one read)
- `"hel"` then `"loworld"` (two reads)
- `"h"` `"e"` `"l"` `"l"` `"o"` `"w"` `"o"` `"r"` `"l"` `"d"` (ten reads!)

TCP is a **stream protocol**, not a message protocol. Framing solves this by
defining message boundaries.

### Length-prefixed framing

Each message is preceded by its length:

```
[4 bytes: length N][N bytes: payload]
```

Implementation:

```rust
async fn read_message(reader: &mut (impl AsyncRead + Unpin)) -> io::Result<Vec<u8>> {
    let mut len_buf = [0u8; 4];
    reader.read_exact(&mut len_buf).await?;
    let len = u32::from_be_bytes(len_buf) as usize;

    let mut payload = vec![0u8; len];
    reader.read_exact(&mut payload).await?;
    Ok(payload)
}

async fn write_message(writer: &mut (impl AsyncWrite + Unpin), data: &[u8]) -> io::Result<()> {
    let len = (data.len() as u32).to_be_bytes();
    writer.write_all(&len).await?;
    writer.write_all(data).await?;
    Ok(())
}
```

### Delimiter-based framing (newlines)

```rust
use tokio::io::{AsyncBufReadExt, BufReader};

async fn read_line(reader: &mut BufReader<TcpStream>) -> io::Result<String> {
    let mut line = String::new();
    reader.read_line(&mut line).await?;
    Ok(line)
}
```

`read_line()` reads until `\n`. For more complex delimiters, use
`read_until(delimiter, &mut buf)`.

### `tokio_util::codec` — the professional approach

For production code, use Tokio's codec framework:

```rust
use tokio_util::codec::{Framed, LinesCodec, LengthDelimitedCodec};

// Lines-based protocol
let framed = Framed::new(stream, LinesCodec::new());
// let mut stream = framed; // Framed implements Stream + Sink

// Length-prefixed protocol
let framed = Framed::new(stream, LengthDelimitedCodec::new());
```

`Framed` wraps a byte stream and produces a `Stream` of messages and a `Sink`
for sending. We'll use `Framed` extensively in the Redis protocol exercise.

### Writing a custom `Decoder` / `Encoder`

Implement the `Decoder` and `Encoder` traits from `tokio_util::codec`:

```rust
use tokio_util::codec::{Decoder, Encoder};
use bytes::{Buf, BufMut, BytesMut};

struct RedisCodec;

impl Decoder for RedisCodec {
    type Item = RedisMessage;
    type Error = io::Error;

    fn decode(&mut self, src: &mut BytesMut) -> Result<Option<Self::Item>, Self::Error> {
        if src.is_empty() {
            return Ok(None);  // need more data
        }
        // Parse RESP protocol from `src`
        // If complete message: Ok(Some(message))
        // If incomplete: Ok(None)  — Framed will read more data and call decode again
        todo!()
    }
}

impl Encoder<RedisMessage> for RedisCodec {
    type Error = io::Error;

    fn encode(&mut self, item: RedisMessage, dst: &mut BytesMut) -> Result<(), Self::Error> {
        // Write RESP encoding into `dst`
        todo!()
    }
}
```

The key insight: `decode` returns `Ok(None)` when more data is needed.
`Framed` will read more bytes from the underlying stream and call `decode`
again. You never deal with partial reads manually.

## The `bytes` crate

`Bytes` and `BytesMut` are reference-counted byte buffers optimized for
zero-copy slicing:

```rust
use bytes::{Bytes, BytesMut, BufMut};

// Bytes: immutable, shared, zero-copy slice
let data = Bytes::from("hello world");
let slice = data.slice(0..5);  // zero-copy: shares underlying buffer
assert_eq!(&slice[..], b"hello");

// BytesMut: mutable, grows as needed
let mut buf = BytesMut::with_capacity(1024);
buf.put_u32(42);
buf.put_slice(b"payload");
```

Benefits over `Vec<u8>`:
- `slice()` is zero-copy (reference-counted).
- Cheap to clone (`Bytes` is `Arc`-backed).
- `split_to(n)` splits off the first `n` bytes into a new `Bytes`, advancing
  the buffer (useful for framing).

### `Buf` and `BufMut` traits

These traits from the `bytes` crate provide efficient reading/writing of
typed values from byte buffers:

```rust
use bytes::{Buf, BufMut};

let mut buf = BytesMut::new();
buf.put_u32(0xDEAD_BEEF);
buf.put_f64(3.14159);

let mut reader = buf.freeze();  // Bytes implements Buf
let val: u32 = reader.get_u32();
let pi: f64 = reader.get_f64();
```

## Exercise 8.1: Implement a Redis protocol framer

Implement RESP (REdis Serialization Protocol) framing using `tokio_util::codec`:

```
+OK\r\n           — Simple String
-ERR message\r\n   — Error
:42\r\n            — Integer
$5\r\nhello\r\n    — Bulk String
*2\r\n$3\r\nGET\r\n$3\r\nkey\r\n  — Array
```

1. Write a `RespCodec` that implements `Decoder` and `Encoder`.
2. Use `BytesMut` for the decode buffer.
3. Handle incomplete messages (return `Ok(None)`).
4. Test with a known RESP-serialized command and response.

## Exercise 8.2: Proxy with framing

Write a simple TCP proxy:
1. Listen on port 8081.
2. Connect to some upstream (e.g., port 8080 where your echo server runs).
3. Forward data in both directions.
4. Use `io::copy` and `into_split` to read from one socket and write to the
   other.
5. Handle the case where one side closes before the other.

## Summary

- `AsyncReadExt` and `AsyncWriteExt` provide convenience methods on top of
  the low-level poll traits.
- `BufReader`/`BufWriter` reduce syscall overhead.
- Framing turns byte streams into structured messages. Use `tokio_util::codec`
  for production code.
- `Bytes` enables zero-copy slicing; `BytesMut` is a growable buffer.
- `Decoder::decode` returns `Ok(None)` when it needs more data—the framework
  handles reading.

**Next: Chapter 9 —** `select!`: racing futures, timeouts, and the art of
doing multiple things at once within a single task.
