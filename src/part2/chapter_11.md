# Chapter 11 — Bridging Sync and Async

The world is not fully async. File system operations, C libraries, and legacy
code are synchronous. Meanwhile, async code sometimes needs to be called from
synchronous contexts (like `main` before `#[tokio::main]`). This chapter covers
the bridges.

## Calling async from sync: `block_on`

You have a synchronous `fn main()` (or a function called from sync code) and
need to run async code:

```rust
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    let result = rt.block_on(async {
        reqwest::get("https://example.com").await
    });
    println!("{:?}", result);
}
```

`block_on` enters the async world, runs the future to completion, and returns
the result. It blocks the current thread.

**Rules for `block_on`:**
- Don't call `block_on` from within an async context (creates nested runtimes).
- Don't call `block_on` from inside `spawn_blocking` (same reason).
- It's OK in `main()`, tests, or synchronous library entry points.

> **`#[tokio::main]`** is syntactic sugar for this exact pattern. The macro
> generates a synchronous `fn main()` that calls `block_on`.

## Calling sync from async: `spawn_blocking`

We introduced `spawn_blocking` in Chapter 5. Here's the full picture:

```rust
let result = tokio::task::spawn_blocking(|| {
    // This runs on a dedicated thread pool (separate from async workers)
    std::thread::sleep(Duration::from_secs(2));
    42
}).await.unwrap();
```

`spawn_blocking` takes a closure (not a future) and runs it on a separate
thread pool. The async task yields until the closure completes.

### When to use `spawn_blocking`

Yes:
- `std::fs::read`, `std::fs::write` (file I/O is synchronous on most OSes)
- CPU-intensive work (> 1ms)
- Calling synchronous C libraries
- `std::thread::sleep` (use `tokio::time::sleep` in async!)

No:
- Async I/O (use `tokio::fs` or `tokio::net`)
- Quick operations (< 100µs)
- `Mutex::lock()` (just lock it, it's fast enough)

### `spawn_blocking` pool size

The default pool size is 512 threads. You can configure it:

```rust
let rt = tokio::runtime::Builder::new_multi_thread()
    .max_blocking_threads(256)
    .build()
    .unwrap();
```

If all blocking threads are busy, `spawn_blocking` **waits** for one to become
available (it's async—the calling task yields).

## `block_in_place` — yield without moving

Sometimes you need to run blocking code *right now* without spawning a
separate task. `block_in_place` tells the runtime "I'm about to block this
worker thread—please move other tasks to different threads":

```rust
let result = tokio::task::block_in_place(|| {
    // This blocks the current thread, but Tokio compensates
    // by moving other tasks to different worker threads.
    std::thread::sleep(Duration::from_secs(5));
    42
});
```

`block_in_place` is *not* async. It blocks the caller. Use only when:
- You cannot restructure to use `spawn_blocking` (e.g., you're inside a `Drop`
  impl).
- You're on a multi-threaded runtime (on current-thread, it hangs everything).

**Prefer `spawn_blocking`.** Use `block_in_place` only as a last resort.

## Async callbacks from sync code

Sometimes sync code needs to notify async code about an event (e.g., a signal
handler, a C callback). The pattern: use a channel.

```rust
use tokio::sync::oneshot;

fn sync_callback(tx: std::sync::mpsc::Sender<Event>) {
    // Called from synchronous context
    tx.send(Event::SomethingHappened).unwrap();
}

#[tokio::main]
async fn main() {
    let (tx, rx) = tokio::sync::mpsc::channel(32);

    // Hand `tx` to sync code (it's Send, can cross thread boundaries)
    std::thread::spawn(move || {
        sync_callback(tx);
    });

    // Receive in async context
    while let Some(event) = rx.recv().await {
        handle_event(event).await;
    }
}
```

The `tokio::sync::mpsc::Sender` is `Send` and can be moved to a sync thread.
The async side `.await`s the receiver.

### Alternative: `Notify`

```rust
use tokio::sync::Notify;
use std::sync::Arc;

let notify = Arc::new(Notify::new());

// Sync side
let notify2 = notify.clone();
std::thread::spawn(move || {
    do_sync_work();
    notify2.notify_one();  // wake up one waiter
});

// Async side
notify.notified().await;
```

`Notify` is lighter than a channel when you just need to signal "something
happened" without sending data.

## `tokio::fs` vs `std::fs`

Tokio provides `tokio::fs` which looks async but actually uses `spawn_blocking`
internally:

```rust
// These are equivalent:
let data = tokio::fs::read("file.txt").await?;
let data = tokio::task::spawn_blocking(|| std::fs::read("file.txt")).await??;
```

Use `tokio::fs` for convenience. For high-performance file I/O on Linux, look
into `io_uring` via `tokio-uring` (out of scope for this book).

## `tokio::task::LocalSet` — non-`Send` futures

Sometimes you want to spawn a future that's **not** `Send` (e.g., it holds an
`Rc`, or borrows thread-local data). `LocalSet` lets you do this on the
current thread:

```rust
#[tokio::main(flavor = "current_thread")]
async fn main() {
    let local = tokio::task::LocalSet::new();

    local.run_until(async {
        // Spawn !Send futures
        let rc = std::rc::Rc::new(42);
        tokio::task::spawn_local(async move {
            println!("rc: {}", rc);
        });
    }).await;
}
```

`spawn_local` spawns on the `LocalSet`, which guarantees the task stays on the
same thread. `LocalSet` requires the `current_thread` runtime (or an explicit
`LocalSet` on multi-threaded).

## Exercise 11.1: Sync wrapper for an async library

You have an async function:

```rust
async fn fetch_data(url: &str) -> Result<String, reqwest::Error> {
    reqwest::get(url).await?.text().await
}
```

Write a synchronous wrapper:

```rust
fn fetch_data_sync(url: &str) -> Result<String, reqwest::Error> {
    // Hint: create a runtime, block_on
    todo!()
}
```

Discuss why creating a runtime on every call is inefficient, and how you'd
cache it.

## Exercise 11.2: File logger

Build a logger that:
1. Receives log messages via a channel.
2. Writes them to a file.
3. Uses `spawn_blocking` for file writes (since `std::fs` is blocking).
4. Flushes periodically (every 5 seconds) and on shutdown.

## Summary

- `block_on`: enter async from sync. Don't nest runtimes.
- `spawn_blocking`: offload sync work to a separate thread pool.
- `block_in_place`: last-resort blocking on a worker thread.
- Channels bridge sync and async (Sender is `Send`).
- `Notify` signals events without data.
- `tokio::fs` wraps `spawn_blocking` for file I/O.

**Next: Chapter 12 —** Timers, intervals, timeouts, and the art of not waiting
forever.
