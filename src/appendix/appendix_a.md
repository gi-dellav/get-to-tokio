# Appendix A — Async Rust Cheat Sheet

Quick answers to the questions that come up every time you write async Rust.

## `Send` and `'static` for `tokio::spawn`

```rust
tokio::spawn(future);
// future must be:
//   Send       — can be moved between threads
//   'static    — owns all its data (or borrows only 'static data)
```

**Fix `!Send`:** Drop `MutexGuard`, `RwLockReadGuard`, `Rc`, `RefCell`, `*mut`
before any `.await`.

**Fix `! 'static`:** Use `async move` to give ownership to the task. Clone or
`Arc` shared data.

## `Mutex` rules

| Mutex type | Hold across `.await`? | Notes |
|-----------|----------------------|-------|
| `std::sync::Mutex` | **NO** | Blocks the OS thread if another task on the same thread tries to lock. Also `!Send`. |
| `tokio::sync::Mutex` | **Yes, but...** | Works across `.await` but serializes all access. Use only when you must hold across yield and contention is low. |

```rust
// BAD
async fn bad(mutex: &std::sync::Mutex<i32>) {
    let mut g = mutex.lock().unwrap();
    tokio::time::sleep(Duration::from_secs(1)).await;  // DEADLOCK (same thread)
    *g += 1;
}

// GOOD
async fn good(mutex: &std::sync::Mutex<i32>) {
    {
        let mut g = mutex.lock().unwrap();
        *g += 1;
    }  // drop guard
    tokio::time::sleep(Duration::from_secs(1)).await;  // safe
}
```

## `Pin` rules

| Situation | What to do |
|-----------|-----------|
| `.await` in async fn | Nothing—compiler handles it |
| Iterating a stream | `tokio::pin!(stream);` then `.next().await` |
| Storing `dyn Future` | `Box::pin(future)` |
| Struct with pinned future field | `#[pin_project]` + `#[pin]` field |
| Manual `poll()` call | `Pin::new(&mut future)` if `Unpin`; otherwise `Box::pin` |

## Common compiler errors

### "future cannot be sent between threads safely"

```
error: future cannot be sent between threads safely
  --> src/main.rs:5:5
   |
5  |     tokio::spawn(async {
   |     ^^^^^^^^^^^^ future created by async block is not `Send`
```

**Cause:** The future holds a `!Send` type across an `.await`. Typically
`MutexGuard`, `Rc`, or a raw pointer.

**Fix:** Drop the `!Send` type before the `.await`:

```rust
tokio::spawn(async {
    let guard = mutex.lock().unwrap();
    let value = *guard;
    drop(guard);  // explicit drop before .await
    async_operation(value).await;
});
```

### "borrowed data escapes outside of function"

```
error[E0521]: borrowed data escapes outside of function
  --> src/main.rs:3:18
   |
3  |     let local = String::from("hello");
   |         ----- `local` is borrowed here
4  |     tokio::spawn(async {
   |                  ^^^^^
5  |         println!("{}", local);
   |                        ----- borrow used later
```

**Cause:** The future borrows non-`'static` data.

**Fix:** Clone or move into the async block:

```rust
tokio::spawn(async move {
    println!("{}", local);  // local is moved, not borrowed
});
```

### "`Pin<&mut F>` cannot be unpinned"

**Cause:** Calling a method that needs `Pin<&mut Self>` on a `!Unpin` type
through `&mut self`.

**Fix:** Use `tokio::pin!` or `Box::pin`:

```rust
let stream = some_stream();
tokio::pin!(stream);
stream.next().await;  // OK
```

## `async move` vs `async`

```rust
let data = vec![1, 2, 3];

// async: borrows data — can't be spawned, can't outlive data
let f = async {
    println!("{:?}", data);
};

// async move: owns data — can be spawned, lives independently
let f = async move {
    println!("{:?}", data);
};
```

## `select!` pitfalls

```rust
// BAD: both branches borrow `data` mutably
tokio::select! {
    _ = async { data.push(1); } => {}
    _ = async { data.push(2); } => {}  // ERROR
}

// GOOD: only one branch borrows
tokio::select! {
    _ = async { data.push(1); } => {}
    _ = sleep(Duration::from_secs(1)) => {}
}
```

## Stream gotchas

```rust
// BAD: stream is not pinned
while let Some(x) = stream.next().await {}  // ERROR

// GOOD: pin first
tokio::pin!(stream);
while let Some(x) = stream.next().await {}

// GOOD: for_each handles pinning internally
stream.for_each(|x| async move { ... }).await;
```

## `block_on` nesting

```rust
// BAD: nesting runtimes
#[tokio::main]
async fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        // ERROR: Cannot start a runtime from within a runtime
    });
}

// GOOD: don't nest
#[tokio::main]
async fn main() {
    // You're already in a runtime
}

// OK: block_on from sync code
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async { /* ... */ });
}
```

## Quick decision tree

```
Need to run something concurrently?
├── I/O-bound (network, file)? → tokio::spawn
├── CPU-bound (< 1ms)? → just do it inline
├── CPU-bound (> 1ms)? → tokio::task::spawn_blocking
└── Parallel CPU? → rayon inside spawn_blocking

Need shared mutable state?
├── Lock held briefly, no .await? → std::sync::Mutex
├── Lock held across .await, low contention? → tokio::sync::Mutex
├── Read-heavy? → std::sync::RwLock
└── High contention? → Shard the mutex

Need communication between tasks?
├── Work queue? → mpsc::channel
├── Request/response? → oneshot::channel
├── Pub/sub? → broadcast::channel
└── Latest value? → watch::channel

Need to handle cancellation?
├── Graceful shutdown? → CancellationToken
├── Timeout on operation? → tokio::time::timeout
├── Racing two futures? → tokio::select!
└── Force-cancel task? → JoinHandle::abort()
```
