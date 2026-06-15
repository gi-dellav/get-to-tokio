# Chapter 1 — What Async Rust Actually Is

Let's start with the most important sentence in this book:

> **A `Future` is a state machine that can be polled. Calling an `async fn`
> does not run it. `.await` drives it forward, one step at a time, until it
> produces a value.**

If you remember nothing else from this chapter, remember that.

## The problem: blocking is wasteful

Consider a synchronous TCP echo server:

```rust
use std::net::{TcpListener, TcpStream};
use std::io::{Read, Write};

fn handle_client(mut stream: TcpStream) {
    let mut buf = [0u8; 1024];
    loop {
        let n = stream.read(&mut buf).unwrap();
        if n == 0 { break; }  // EOF
        stream.write_all(&buf[..n]).unwrap();
    }
}

fn main() {
    let listener = TcpListener::bind("127.0.0.1:8080").unwrap();
    for stream in listener.incoming() {
        let stream = stream.unwrap();
        std::thread::spawn(|| handle_client(stream));
    }
}
```

This works. But `stream.read()` **blocks the entire OS thread** until data
arrives. If you have 10,000 connections, you need 10,000 OS threads. Each
thread has a stack (typically 2–8 MiB), so 10,000 threads = 20–80 GiB of memory
just for stacks. Plus, the OS spends more time context-switching threads than
doing actual work.

We need a way to handle many connections with few threads. This is the
"c10k problem," and async I/O solves it.

## Async I/O: register interest, get notified

The core idea: instead of blocking, tell the OS "wake me up when this socket
has data." While waiting, the thread can handle other connections.

Tokio uses **epoll** (Linux), **kqueue** (macOS), or **IOCP** (Windows) under
the hood—all system calls that let you monitor thousands of file descriptors
from a single thread.

But syscalls are messy. We want a nice abstraction. That abstraction is the
`Future` trait.

## The `Future` trait

Here it is, from the standard library:

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

A `Future` has one method: `poll`. You call it, and it returns one of:

- `Poll::Ready(value)` — "I'm done, here's the result."
- `Poll::Pending` — "I'm not ready yet. Call me again later, after you've
  arranged for me to be woken up."

The `Pin<&mut Self>` and `Context` parts look weird. We'll cover `Pin` in
Chapter 3 and `Context` right now.

## `Context` and `Waker`

The `Context` argument carries a **`Waker`**. A `Waker` is a handle that, when
invoked, tells the executor "hey, this future is ready to make progress—please
poll it again."

The contract is simple: **if you return `Poll::Pending`, you must have
stored the waker somewhere that will call `.wake()` when progress is possible.**

If you return `Pending` without arranging a wakeup, your future will **never be
polled again** and your program stalls forever.

> This is the most common async Rust bug. We'll hammer on it throughout Part I.

## Lazy evaluation: `async fn` does nothing until awaited

This surprises everyone:

```rust
async fn hello() {
    println!("Hello!");
}

#[tokio::main]
async fn main() {
    let f = hello();  // Nothing printed yet!
    // ...do other work...
    f.await;           // NOW "Hello!" is printed
}
```

`hello()` doesn't execute the function body. It constructs a **future**—a value
that implements `Future<Output = ()>`. The actual work happens when you
`.await` it.

Think of `async fn` as a future factory. It packages up the function body into
a state machine and hands it to you. You drive that state machine by polling it
(via `.await`).

## Futures as state machines

When you write an `async fn`, the compiler transforms it into an enum, one
variant per `.await` point. Here's a simplified view:

```rust
async fn fetch_two(url1: &str, url2: &str) -> (String, String) {
    let body1 = reqwest::get(url1).await.unwrap().text().await.unwrap();
    let body2 = reqwest::get(url2).await.unwrap().text().await.unwrap();
    (body1, body2)
}
```

The compiler generates something like:

```rust
enum FetchTwoFuture<'a> {
    Start { url1: &'a str, url2: &'a str },
    AfterFirstGet { /* saved state */ },
    AfterFirstText { /* saved state */ },
    AfterSecondGet { /* saved state */ },
    AfterSecondText { /* saved state */ },
    Done,
}
```

Each `.await` point is a state transition. The compiler saves every live local
variable into the enum variant so it can resume where it left off.

This is why `async fn` has no separate stack—the state is stored inline in the
future struct. This makes async tasks **much** lighter than OS threads (bytes,
not megabytes).

## Writing a future by hand: `Delay`

Let's write our own future to demystify things. `Delay` waits until a specified
instant has passed:

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll, Waker};
use std::time::{Duration, Instant};
use std::thread;

struct Delay {
    until: Instant,
    waker: Option<Waker>,
}

impl Delay {
    fn new(dur: Duration) -> Self {
        Delay {
            until: Instant::now() + dur,
            waker: None,
        }
    }
}

impl Future for Delay {
    type Output = ();

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if Instant::now() >= self.until {
            return Poll::Ready(());
        }

        // Not ready—store the waker and arrange to be woken
        self.waker = Some(cx.waker().clone());
        let until = self.until;
        let waker = cx.waker().clone();
        thread::spawn(move || {
            let now = Instant::now();
            if now < until {
                thread::sleep(until - now);
            }
            waker.wake();
        });

        Poll::Pending
    }
}
```

A few things to notice:

1. We spawn a **real OS thread** that sleeps, then calls `waker.wake()`. In
   production Tokio uses OS timers (`timerfd` on Linux), not sleeping threads.
   This is just for illustration.

2. We **clone the waker** before moving it into the thread. Wakers are cheap to
   clone (they're reference-counted handles).

3. When `waker.wake()` fires, the executor will call `poll` again on this
   future. On that second poll, `Instant::now() >= self.until` will be `true`,
   and we return `Ready`.

> **Exercise 1.1:** Run this `Delay` future with a simple executor. You'll
> build that executor in Chapter 2.

## The `.await` expansion

When you write:

```rust
let result = some_future.await;
```

The compiler transforms it to (approximately):

```rust
let mut future = some_future;
let result = loop {
    match Pin::new(&mut future).poll(cx) {
        Poll::Ready(val) => break val,
        Poll::Pending => return Poll::Pending, // propagate to caller
    }
};
```

The `return Poll::Pending` is the crucial part. If a nested future isn't ready,
**our future also isn't ready**, so we propagate the `Pending` upward. The waker
from the nested future is already registered (it got `cx` passed through), so
when the nested future wakes, our future gets polled again, which will poll the
nested future again, and so on.

> This is why `.await` only works inside `async fn`—it needs to return
> `Poll::Pending` to *its* caller, which is only possible in a function that
> returns `Poll`.

## The `Send` bound on spawned tasks

When you write `tokio::spawn(my_future)`, the future must be `Send`. This is
because Tokio's multi-threaded executor may move tasks between threads to
balance work.

A future is `Send` if all the data it holds across `.await` points is `Send`.
The most common violation: holding a **non-Send guard** across `.await`.

```rust
// BAD: MutexGuard is not Send
async fn bad(tx: Arc<Mutex<i32>>) {
    let mut guard = tx.lock().unwrap();  // MutexGuard is !Send
    do_something().await;                 // COMPILE ERROR
    *guard += 1;
}
```

Fix: drop the guard before `.await`:

```rust
async fn good(tx: Arc<Mutex<i32>>) {
    {
        let mut guard = tx.lock().unwrap();
        *guard += 1;
    }  // guard dropped here
    do_something().await;  // OK
}
```

We'll cover this pattern extensively in Chapter 6.

## The `'static` bound

`tokio::spawn` also requires `'static`—the future must not borrow data from the
calling scope. This prevents use-after-free: the spawned task might outlive the
scope that created it.

```rust
// BAD: string borrowed from local
let local = String::from("hello");
tokio::spawn(async {
    println!("{}", local);  // COMPILE ERROR: local may not live long enough
});

// GOOD: move ownership into the task
let local = String::from("hello");
tokio::spawn(async move {
    println!("{}", local);  // OK: local is owned by the task
});
```

The `async move` block takes ownership of `local` (like a closure with `move`).
Now the task owns its data and can live as long as it needs.

## Summary

- A `Future` is a state machine that returns `Poll::Ready` or `Poll::Pending`
  when polled.
- If you return `Pending`, you must have stored the waker somewhere.
- `async fn` creates a future; `.await` drives it.
- `tokio::spawn` needs `Send` (for multi-threaded scheduling) and `'static`
  (for memory safety across task lifetimes).
- Use `async move` blocks to give tasks ownership of their data.

**Next: Chapter 2 —** We'll build a mini executor and see how polling actually
works in a loop. You'll finally see the full picture of async execution.
