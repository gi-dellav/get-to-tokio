# Chapter 4 — Hello Tokio

Time to put everything together. We'll build an async echo server with
`tokio::net::TcpListener`, explore `AsyncReadExt` and `AsyncWriteExt`, and
learn how async I/O differs from synchronous I/O.

## Your first async program

```rust
#[tokio::main]
async fn main() {
    println!("Hello from async main!");
}
```

That's it. `cargo run` and you're async. But what's happening? The `#[tokio::main]`
macro creates a Tokio runtime, calls `block_on` with your `main` function's
future, and runs the executor loop until your future completes.

## Async networking: `TcpListener` and `TcpStream`

The async equivalents of `std::net::TcpListener` and `std::net::TcpStream` live
in `tokio::net`:

```rust
use tokio::net::{TcpListener, TcpStream};

#[tokio::main]
async fn main() -> tokio::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    println!("Listening on port 8080");

    loop {
        let (stream, addr) = listener.accept().await?;
        println!("Connection from {}", addr);
        tokio::spawn(handle_connection(stream));
    }
}

async fn handle_connection(mut stream: TcpStream) {
    // We'll fill this in
}
```

Key differences from `std`:
1. `bind` is async—it registers the socket with the OS event loop.
2. `accept()` is async—it yields until a connection arrives.
3. We `spawn` a task per connection (lightweight, unlike threads).

## `AsyncReadExt` and `AsyncWriteExt`

Tokio's I/O traits extend `tokio::io::AsyncRead` and `tokio::io::AsyncWrite`
with convenience methods:

```rust
use tokio::io::{AsyncReadExt, AsyncWriteExt};
```

These traits must be in scope to use their methods (standard Rust orphan-rule
workaround).

### Reading

```rust
async fn handle_connection(mut stream: TcpStream) {
    let mut buf = vec![0u8; 1024];

    loop {
        let n = stream.read(&mut buf).await.unwrap();
        if n == 0 {
            // EOF: the client closed the connection
            break;
        }
        // Echo the bytes back
        stream.write_all(&buf[..n]).await.unwrap();
    }
}
```

- `read(&mut [u8])` — reads up to `buf.len()` bytes. Returns `Ok(n)` where `n`
  is the number of bytes read. `Ok(0)` means EOF.
- `write_all(&[u8])` — writes the entire buffer, retrying until done. If the
  peer disconnects, returns an error.

### The echo server, complete

```rust
use tokio::net::TcpListener;
use tokio::io::{AsyncReadExt, AsyncWriteExt};

#[tokio::main]
async fn main() -> tokio::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;

    loop {
        let (mut stream, _) = listener.accept().await?;
        tokio::spawn(async move {
            let mut buf = vec![0u8; 1024];
            loop {
                match stream.read(&mut buf).await {
                    Ok(0) => return,  // EOF
                    Ok(n) => {
                        if stream.write_all(&buf[..n]).await.is_err() {
                            return;  // client disconnected
                        }
                    }
                    Err(_) => return,
                }
            }
        });
    }
}
```

### Three variations

**Variation 1: `io::copy`** — mirror everything with one line:

```rust
// In the spawned task:
let (mut reader, mut writer) = stream.into_split();
tokio::io::copy(&mut reader, &mut writer).await.unwrap();
```

`copy` reads from the reader and writes to the writer until EOF. It uses an
internal buffer and does zero-copy where possible (using `splice` on Linux).

**Variation 2: `split`** — read and write from different tasks:

```rust
let (reader, writer) = stream.into_split();
// Spawn a task that copies reader -> writer (echo)
tokio::spawn(async move {
    let mut writer = writer;
    let mut reader = reader;
    tokio::io::copy(&mut reader, &mut writer).await.unwrap();
});
```

`into_split()` gives you `OwnedReadHalf` and `OwnedWriteHalf`, which can be
moved to different tasks. This is useful when reading and writing are
independent (e.g., forwarding data between two sockets in a proxy).

**Variation 3: Manual read/write with `select!`** — we'll cover this in Chapter
9.

## EOF handling

`Ok(0)` from `read` means "the peer has closed their send side" (TCP FIN).
This is the only way to detect EOF in async Rust:

- **Not an error.** `Ok(0)` is a successful read of zero bytes.
- **After EOF on read**, you can still write to the socket (the connection is
  half-open). But most protocols close both sides when done.
- **`write_all` errors** usually mean the peer disconnected. Handle them
  gracefully—don't panic.

## Buffer strategies

Async tasks are tiny, but they still hold whatever data you allocate. A task
with a 1 MiB buffer costs ~1 MiB. With 10,000 connections, that's 10 GiB.

**Strategy 1: Small fixed buffers.** Start with 4 KiB or 8 KiB. Most requests
are small.

```rust
let mut buf = vec![0u8; 4096];  // per-task: 4 KiB
```

**Strategy 2: Grow on demand.** Start small, expand if needed.

```rust
let mut buf = Vec::with_capacity(256);
// ... read into buf, maybe resize ...
```

**Strategy 3: `BytesMut` from the `bytes` crate.** Reference-counted,
zero-copy buffer for sharing data between tasks:

```rust
use bytes::BytesMut;

let mut buf = BytesMut::with_capacity(4096);
// read into buf, then split off the filled portion
```

We'll use `Bytes` and `BytesMut` extensively starting in Chapter 8.

## Exercise 4.1: The echo server

Build and run the echo server. Test it with `nc` (netcat):

```bash
echo "hello world" | nc localhost 8080
#> hello world
```

## Exercise 4.2: Connection counter

Add an `Arc<AtomicUsize>` that counts active connections. Increment on accept,
decrement when the handler returns. Print the count each time it changes.

## Exercise 4.3: Graceful shutdown on Ctrl+C

Use `tokio::signal::ctrl_c()` to catch Ctrl+C and stop accepting new
connections. Signal existing connections to complete (don't worry about
draining them yet—that's Chapter 12).

```rust
use tokio::signal;

tokio::select! {
    _ = accept_loop() => {},
    _ = signal::ctrl_c() => {
        println!("Shutting down...");
    },
}
```

We'll cover `select!` in Chapter 9. For now, use this as a taste.

## Summary

- `tokio::net::TcpListener` and `TcpStream` are async versions of `std::net`.
- `AsyncReadExt::read` returns `Ok(0)` on EOF.
- `AsyncWriteExt::write_all` writes the entire buffer.
- Spawn a task per connection—tasks are cheap (single allocation).
- `into_split()` lets you handle read and write independently.
- Buffer size matters at scale: start small.

**Next: Chapter 5 —** A deep dive into tasks, `JoinSet`, and graceful shutdown
patterns.
