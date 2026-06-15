# Chapter 5 — Tasks and Concurrency

Tasks are the unit of concurrency in Tokio. In Chapter 4 we spawned a task per
connection. Now we'll understand tasks in depth: what they cost, how to manage
collections of them, and how to shut them down cleanly.

## What is a task?

A task is a **top-level future** that the executor polls independently. Tasks
are:

- **Lightweight:** ~64 bytes of overhead (plus the future's own state).
- **Cooperatively scheduled:** A task runs until it hits an `.await` point,
  then the executor may switch to another task.
- **`Send + 'static`:** They must own their data and be movable between threads.

> Tokio's tasks are *not* green threads. There's no preemption and no task-local
> stack. A task that never `.await`s blocks its worker thread entirely.

## `tokio::spawn` in detail

```rust
pub fn spawn<F>(future: F) -> JoinHandle<F::Output>
where
    F: Future + Send + 'static,
    F::Output: Send + 'static,
```

`spawn` returns a `JoinHandle`, which is itself a future. Await it to get the
task's result:

```rust
let handle = tokio::spawn(async { 42 });
let result = handle.await.unwrap();  // 42
```

### Panic propagation

If the spawned task panics, `handle.await` returns `Err(JoinError)`. The error
contains the panic payload:

```rust
let handle = tokio::spawn(async {
    panic!("oops");
});
match handle.await {
    Ok(_) => unreachable!(),
    Err(e) => println!("Task panicked: {}", e),
}
```

> **Important:** Unwrap `JoinHandle` only if you're sure the task won't panic.
> In production, always handle `JoinError`. A panicking task shouldn't bring
> down the whole server.

### Fire-and-forget

If you don't care about the result, just don't await the `JoinHandle`. The task
keeps running in the background:

```rust
tokio::spawn(async {
    // This runs independently
    do_background_work().await;
});
// The JoinHandle is dropped, but the task continues
```

When the `JoinHandle` is dropped, the task is **not** cancelled—it keeps
running. (Cancellation requires `CancellationToken` or `abort()`, which we'll
cover later.)

## `JoinSet` — managing collections of tasks

When you spawn many tasks (e.g., one per connection), you need to track them.
`JoinSet` is a collection that lets you spawn tasks and await their completion
in order:

```rust
use tokio::task::JoinSet;

let mut set = JoinSet::new();

// Spawn some tasks
for i in 0..10 {
    set.spawn(async move {
        tokio::time::sleep(Duration::from_millis(i * 100)).await;
        i
    });
}

// Await them as they complete
while let Some(result) = set.join_next().await {
    match result {
        Ok(val) => println!("Task returned {}", val),
        Err(e) => println!("Task panicked: {}", e),
    }
}
```

`join_next()` returns `Some(Ok(output))` when any task completes. The order is
**completion order**, not spawn order. If you need spawn order, use
`JoinSet::join_all()` to collect into a `Vec`.

### Common pattern: connection server with `JoinSet`

```rust
use tokio::net::TcpListener;
use tokio::task::JoinSet;

async fn run_server() -> tokio::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:8080").await?;
    let mut connections = JoinSet::new();

    loop {
        tokio::select! {
            result = listener.accept() => {
                let (stream, addr) = result?;
                connections.spawn(handle(stream, addr));
            }
            Some(result) = connections.join_next() => {
                // A connection completed. Log it, handle error, or ignore.
                if let Err(e) = result {
                    eprintln!("Connection task panicked: {}", e);
                }
            }
        }
    }
}
```

This pattern handles both new connections and completed ones in a single loop.
We'll refine it with graceful shutdown in Chapter 12.

## Graceful shutdown

"Graceful shutdown" means: stop accepting new work, finish in-flight work, then
exit. Tokio provides `CancellationToken` for this:

```rust
use tokio_util::sync::CancellationToken;

#[tokio::main]
async fn main() {
    let token = CancellationToken::new();

    // Spawn some workers
    for i in 0..5 {
        let token = token.clone();
        tokio::spawn(async move {
            loop {
                tokio::select! {
                    _ = token.cancelled() => {
                        println!("Worker {} shutting down", i);
                        return;
                    }
                    _ = tokio::time::sleep(Duration::from_secs(1)) => {
                        println!("Worker {} working...", i);
                    }
                }
            }
        });
    }

    // Simulate running for 3 seconds, then shutdown
    tokio::time::sleep(Duration::from_secs(3)).await;
    println!("Initiating shutdown...");
    token.cancel();
    // Give workers time to finish
    tokio::time::sleep(Duration::from_millis(100)).await;
}
```

### How `CancellationToken` works

- `token.cancel()` marks the token as cancelled.
- `token.cancelled()` returns a future that resolves when cancelled.
- You can also check `token.is_cancelled()` synchronously (e.g., before
  starting expensive work).
- Tokens can be cloned (cheap, `Arc`-backed) and sent to multiple tasks.
- You can create child tokens (`token.child_token()`) for subtrees of work.
- Use `token.run_until_cancelled(future)` to run a future until cancellation.

### Graceful shutdown with `Drop`

`CancellationToken` is also useful in `Drop` implementations:

```rust
struct App {
    shutdown: CancellationToken,
}

impl Drop for App {
    fn drop(&mut self) {
        self.shutdown.cancel();
    }
}
```

When the `App` is dropped (e.g., on error), all tasks watching `shutdown` will
cancel.

## CPU-bound work: `spawn_blocking`

What if a task needs to do CPU-heavy work (hashing, image processing, large
JSON parsing)? If you do it in an async task, you **block the worker thread**.
Other tasks on that thread won't make progress until you yield.

Solution: `tokio::task::spawn_blocking`:

```rust
let result = tokio::task::spawn_blocking(|| {
    // This runs on a dedicated blocking thread pool
    expensive_computation()
}).await.unwrap();
```

Tokio maintains a separate thread pool for blocking operations. The default
size is 512 threads (configurable via `tokio::runtime::Builder`). The async
task yields until the blocking work completes.

**When to use `spawn_blocking`:**
- Synchronous file I/O (`std::fs`)
- CPU-intensive computation (> 1ms)
- Synchronous libraries (e.g., `diesel` sync queries)
- Anything that calls `std::thread::sleep`

**When NOT to use `spawn_blocking`:**
- Async I/O (use Tokio's async versions)
- Quick operations (< 100µs)
- `Mutex::lock` operations that complete quickly

## `spawn_blocking` vs `rayon`

`spawn_blocking` is for **convenience**: offload a sync operation to a
different thread pool. `rayon` is for **parallel CPU computation**: split work
across cores.

```rust
// spawn_blocking: one blocking task
let hash = tokio::task::spawn_blocking(|| {
    compute_expensive_hash(&data)
}).await.unwrap();

// rayon: parallel computation across CPU cores
let results = tokio::task::spawn_blocking(|| {
    data.par_iter()
        .map(|item| process(item))
        .collect::<Vec<_>>()
}).await.unwrap();
```

Note: `rayon` work is still inside `spawn_blocking`! Rayon uses its own thread
pool; wrapping it in `spawn_blocking` prevents it from blocking the Tokio
worker.

## Task lifecycle

A task goes through these states:

1. **Spawned** — pushed into the executor's queue.
2. **Running** — a worker thread is polling it.
3. **Suspended** — returned `Pending` and is waiting for a wakeup.
4. **Ready** — waker was called, back in the queue.
5. **Completed** — returned `Ready` or panicked.
6. **Cancelled** — `JoinHandle::abort()` was called.

```rust
let handle = tokio::spawn(async {
    tokio::time::sleep(Duration::from_secs(10)).await;
    println!("Done");
});

// Cancel the task
handle.abort();

match handle.await {
    Err(e) if e.is_cancelled() => println!("Task was cancelled"),
    _ => {}
}
```

`abort()` drops the future at the next `.await` point. It does not kill the
task mid-execution (that's impossible in safe Rust without OS support).

## Exercise 5.1: Concurrent Redis server

Build a minimal Redis-like server:
1. Accept TCP connections.
2. Parse simple commands: `GET key`, `SET key value` (plain text, not RESP).
3. Store data in `Arc<Mutex<HashMap<String, String>>>`.
4. Use `JoinSet` to manage connections.
5. Support graceful shutdown with `CancellationToken`.

## Exercise 5.2: Blocking detection

Write a program that:
1. Spawns 10 tasks, each does `std::thread::sleep(Duration::from_secs(1))`
   (blocking, not async sleep!).
2. Spawns 1 task that prints a message every 100ms.
3. Observe that the printing task is starved.
4. Fix it by moving the blocking sleep to `spawn_blocking`.

## Summary

- Tasks are lightweight (~64 bytes overhead), cooperatively scheduled futures.
- `JoinHandle` awaits task completion; `JoinSet` manages collections.
- `CancellationToken` enables graceful shutdown across tasks.
- `spawn_blocking` offloads CPU/blocking work to a separate thread pool.
- `abort()` cancels a task at its next `.await` point.

**Next: Chapter 6 —** Shared mutable state in the async world. Why
`std::sync::Mutex` is your friend and `tokio::sync::Mutex` is a specialist
tool.
