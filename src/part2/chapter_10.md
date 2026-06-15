# Chapter 10 — Streams: Async Iterators

A `Future` produces one value (eventually). A `Stream` produces zero, one, or
many values over time. Think of it as an async version of `Iterator`.

## The `Stream` trait

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
    ) -> Poll<Option<Self::Item>>;
}

pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

Like `Iterator::next()`, but async: returns `Poll::Ready(Some(item))` when a
value is ready, `Poll::Ready(None)` when the stream is exhausted, and
`Poll::Pending` when waiting for more data.

> The `Stream` trait is in `tokio_stream` (and the `futures` crate), not in
> `std`. The trait is being stabilized in `std::async_iter`—but for now, use
> `tokio_stream::StreamExt`.

## `StreamExt` — the adapter toolbox

```rust
use tokio_stream::StreamExt;
```

`StreamExt` provides combinators similar to `Iterator`:

```rust
// map
let squares = stream.map(|x| x * x);

// filter
let evens = stream.filter(|x| std::future::ready(x % 2 == 0));

// take / skip
let first_five = stream.take(5);
let after_five = stream.skip(5);

// fold
let sum: i32 = stream.fold(0, |acc, x| std::future::ready(acc + x)).await;
```

All adapters are lazy—they don't do anything until the stream is polled.

## Iterating a stream

### With `while let`

```rust
use tokio_stream::StreamExt;

tokio::pin!(stream);  // pin to the stack
while let Some(item) = stream.next().await {
    println!("Got: {}", item);
}
```

`next()` returns `Option<Self::Item>` (like `Iterator::next()`). It requires
`Pin<&mut Self>`, so you must pin the stream first.

### With `for_each`

```rust
stream.for_each(|item| async move {
    println!("Got: {}", item);
}).await;
```

### With `for await` (nightly)

On nightly Rust, you can use `for await` syntax. Production code should use
`while let` or `for_each`.

## Creating streams

### From a channel

```rust
let (tx, rx) = tokio::sync::mpsc::channel(32);

// rx implements Stream
let stream = tokio_stream::wrappers::ReceiverStream::new(rx);

tokio::spawn(async move {
    tx.send(1).await.unwrap();
    tx.send(2).await.unwrap();
    tx.send(3).await.unwrap();
});

while let Some(n) = stream.next().await {
    println!("{}", n);
}
```

### From an iterator (interval-based)

```rust
use tokio_stream::iter;

let stream = iter([1, 2, 3]);
// iter() creates a stream from an IntoIterator; each item is ready immediately
```

### From a `Vec` with delays

```rust
use tokio_stream::{self as stream, StreamExt};
use std::time::Duration;

let items = vec![1, 2, 3];
let stream = stream::iter(items)
    .throttle(Duration::from_millis(100));  // one item every 100ms
```

### The `stream!` macro (from `async-stream`)

```rust
use async_stream::stream;

let s = stream! {
    for i in 0..5 {
        tokio::time::sleep(Duration::from_millis(100)).await;
        yield i;
    }
};

tokio::pin!(s);
while let Some(n) = s.next().await {
    println!("{}", n);
}
```

The `stream!` macro lets you write streams with `yield` syntax, just like
`async fn` lets you write futures with `.await`.

## Merging and selecting from streams

### `merge`

```rust
let s1 = stream::iter([1, 3, 5]);
let s2 = stream::iter([2, 4, 6]);
let merged = s1.merge(s2);
// Produces: 1, 2, 3, 4, 5, 6 (or interleaved; non-deterministic)
```

Items appear in the order the underlying streams produce them.

### `select` (from `futures`)

Like `select!` but for streams: picks the next item from whichever stream
produces first.

## Buffering and concurrency

### `buffer_unordered`

Process items concurrently with limited concurrency:

```rust
let results = stream
    .map(|url| async move { reqwest::get(&url).await })
    .buffer_unordered(5);  // at most 5 concurrent requests
```

`buffer_unordered` polls up to `N` futures concurrently. Results are yielded
in **completion order**, not input order.

### `buffered` (ordered)

```rust
let results = stream
    .map(|url| async move { reqwest::get(&url).await })
    .buffered(5);
```

Same as `buffer_unordered` but yields results in the **original order**.

### `chunks_timeout`

Collect items into batches, flushing after either N items or a timeout:

```rust
let batches = stream.chunks_timeout(10, Duration::from_millis(100));
// yields Vec<Item>: up to 10 items, flushed after 100ms whatever
```

## Wrapping sync and async

### Sync `Iterator` to `Stream`

```rust
use tokio_stream::iter;

let stream = iter(0..10);  // 0, 1, 2, ..., 9
```

### `Stream` to sync `Iterator` (blocking!)

```rust
// Only on current_thread runtime, never in async context
let rt = tokio::runtime::Runtime::new().unwrap();
rt.block_on(async {
    let mut stream = some_stream();
    while let Some(item) = stream.next().await {
        // process item
    }
});
```

### `Interval` as a stream

```rust
use tokio_stream::wrappers::IntervalStream;

let interval = tokio::time::interval(Duration::from_secs(1));
let stream = IntervalStream::new(interval);

tokio::pin!(stream);
while let Some(_) = stream.next().await {
    println!("Tick");
}
```

`tokio::time::interval` itself is a `Stream`-like thing, but wrapping it in
`IntervalStream` gives you the full `StreamExt` API.

## A real example: Redis pub/sub subscriber

```rust
use tokio::net::TcpStream;
use tokio_util::codec::{Framed, LinesCodec};
use tokio_stream::StreamExt;

async fn subscribe(addr: &str, channel: &str) -> Result<()> {
    let stream = TcpStream::connect(addr).await?;
    let mut framed = Framed::new(stream, LinesCodec::new());

    // Send subscribe command
    framed.send(format!("SUBSCRIBE {}", channel)).await?;

    // Read messages as a stream
    while let Some(Ok(line)) = framed.next().await {
        println!("Received: {}", line);
    }

    Ok(())
}
```

`Framed` implements `Stream` (for reading) and `Sink` (for writing). Using
`StreamExt::next()` we can iterate messages naturally.

## Exercise 10.1: Stream pipeline

Build a pipeline that:
1. Creates a stream of numbers 0..100 (emitted every 10ms).
2. Filters to keep only multiples of 7.
3. Squares each remaining number.
4. Collects them into a `Vec`.
5. Uses `buffer_unordered(3)` to "simulate" concurrent processing (map each
   number to a future that sleeps for `n` ms before squaring).

## Exercise 10.2: Redis pub/sub stream

Connect to Redis (or a simple TCP server), subscribe to a channel, and process
messages as a stream pipeline:
1. Receive lines.
2. Parse `*3\r\n$7\r\nmessage\r\n$<channel_len>\r\n<channel>\r\n$<msg_len>\r\n<msg>\r\n`.
3. Filter to messages matching a pattern.
4. Print with timestamp.

## Summary

- `Stream` is the async `Iterator`: `poll_next` returns `Poll<Option<Item>>`.
- `StreamExt` provides combinators (`map`, `filter`, `merge`, `buffer_unordered`).
- Pin the stream before calling `.next()` (use `tokio::pin!` or `Box::pin`).
- `stream!` macro for custom streams with `yield`.
- Channels, intervals, and `Framed` codecs all produce streams.

**Next: Chapter 11 —** Bridging the sync and async worlds. Calling async from
sync, sync from async, and the `spawn_blocking` pattern in production.
