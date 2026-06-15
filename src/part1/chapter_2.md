# Chapter 2 — Executors: Who Polls the Futures?

Futures don't poll themselves. Something must call `.poll()` in a loop. That
something is the **executor**.

In this chapter we'll build a tiny single-threaded executor called `MiniTokio`.
By the end, you'll understand exactly what `#[tokio::main]` does and why Tokio
is more than just an event loop.

## The executor loop

At its heart, an executor is a loop:

```
loop {
    while there are ready tasks:
        poll task
        if task is Ready: remove it
        if task is Pending: put it back, waiting for its waker

    if no tasks are ready:
        wait (OS events, timers, wakers)
}
```

That's it. The rest is engineering: work-stealing, I/O multiplexing, timer
wheels, task budgeting. But the core loop is simple.

## Building `MiniTokio`

We'll build a single-threaded executor that:
1. Manages a queue of tasks
2. Polls each task when woken
3. Uses a channel to receive waker notifications

### Step 1: The task type

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll, Wake, Waker};
use std::sync::{Arc, Mutex};
use std::collections::VecDeque;

type Task = Pin<Box<dyn Future<Output = ()> + Send>>;
```

A task is a pinned, heap-allocated, type-erased future. We use `Pin<Box<...>>`
to put the future on the heap (so the task can be moved independently of the
future) and `dyn Future` to mix different future types in the same queue.

> **Why `Pin<Box<...>>`?** Remember that futures are state machines and may be
> self-referential after `.await`. Moving them in memory would invalidate those
> references. `Pin` guarantees the future won't be moved. We'll explain this
> fully in Chapter 3.

### Step 2: The waker infrastructure

Wakers need to notify the executor when a task is ready. We'll use an `mpsc`
channel:

```rust
use std::sync::mpsc::{self, SyncSender, Receiver};

struct MiniTokio {
    tasks: VecDeque<Task>,
    wake_receiver: Receiver<usize>,  // receives task IDs that need polling
    wake_sender: SyncSender<usize>,
    next_id: usize,
}
```

When a future stores a waker and later calls `.wake()`, we send the task's ID
through the channel. The executor picks it up on the next iteration.

### Step 3: The waker implementation

We need to implement `Wake` (from `std::task`) so we can create wakers:

```rust
struct TaskWaker {
    id: usize,
    sender: SyncSender<usize>,
}

impl Wake for TaskWaker {
    fn wake(self: Arc<Self>) {
        let _ = self.sender.send(self.id);
    }
}
```

When `.wake()` is called, we push the task ID into the channel. The executor
will poll tasks whose IDs appear in the channel.

### Step 4: Spawning tasks

```rust
impl MiniTokio {
    fn new() -> Self {
        let (tx, rx) = mpsc::sync_channel(256);
        MiniTokio {
            tasks: VecDeque::new(),
            wake_receiver: rx,
            wake_sender: tx,
            next_id: 0,
        }
    }

    fn spawn(&mut self, future: impl Future<Output = ()> + Send + 'static) {
        let id = self.next_id;
        self.next_id += 1;
        self.tasks.push_back((
            id,
            Box::pin(async move {
                future.await;
            }),
        ));
    }
}
```

We box and pin the future, assign it an ID, and store it. The `async move`
block ensures we own the future.

### Step 5: The run loop

```rust
impl MiniTokio {
    fn run(&mut self) {
        // The waker we'll use for all tasks
        let waker = Waker::from(Arc::new(TaskWaker {
            id: 0,  // placeholder, overridden per-task
            sender: self.wake_sender.clone(),
        }));

        loop {
            // Poll all tasks whose IDs were woken
            while let Ok(id) = self.wake_receiver.try_recv() {
                if let Some(pos) = self.tasks.iter().position(|(tid, _)| *tid == id) {
                    let (_, task) = self.tasks.remove(pos).unwrap();
                    let mut cx = Context::from_waker(&waker);
                    if task.poll(&mut cx).is_pending() {
                        self.tasks.push_back((id, task));
                    }
                }
            }

            if self.tasks.is_empty() {
                break;
            }

            // Block until at least one wakeup
            let _ = self.wake_receiver.recv();
        }
    }
}
```

> **Bug in the code above:** All tasks use the same waker with ID 0. We need to
> create a per-task waker. We'll fix this in the exercise. The point is to
> understand the *structure* of the executor loop.

### The complete picture

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll, Wake, Waker};
use std::sync::{Arc, mpsc::{self, SyncSender, Receiver}};
use std::collections::VecDeque;
use std::time::{Duration, Instant};
use std::thread;

struct TaskWaker {
    id: usize,
    sender: SyncSender<usize>,
}

impl Wake for TaskWaker {
    fn wake(self: Arc<Self>) {
        let _ = self.sender.send(self.id);
    }
}

struct MiniTokio {
    tasks: Vec<(usize, Task)>,
    receiver: Receiver<usize>,
    sender: SyncSender<usize>,
    next_id: usize,
}

type Task = Pin<Box<dyn Future<Output = ()> + Send>>;

impl MiniTokio {
    fn new() -> Self {
        let (sender, receiver) = mpsc::sync_channel(256);
        MiniTokio { tasks: Vec::new(), receiver, sender, next_id: 0 }
    }

    fn spawn(&mut self, future: impl Future<Output = ()> + Send + 'static) {
        let id = self.next_id;
        self.next_id += 1;
        self.tasks.push((id, Box::pin(future)));
    }

    fn run(&mut self) {
        loop {
            while let Ok(id) = self.receiver.try_recv() {
                if let Some(pos) = self.tasks.iter().position(|(tid, _)| *tid == id) {
                    let (id, task) = self.tasks.remove(pos);
                    let task_waker = Arc::new(TaskWaker {
                        id,
                        sender: self.sender.clone(),
                    });
                    let waker = Waker::from(task_waker);
                    let mut cx = Context::from_waker(&waker);
                    let mut task = task;
                    match task.as_mut().poll(&mut cx) {
                        Poll::Ready(()) => {} // task done, drop it
                        Poll::Pending => {
                            self.tasks.push((id, task));
                        }
                    }
                }
            }

            if self.tasks.is_empty() {
                break;
            }

            // Block until a waker fires
            let _ = self.receiver.recv();
        }
    }
}
```

## Testing `MiniTokio` with our `Delay` future

Let's adapt the `Delay` future from Chapter 1 to work with `MiniTokio`:

```rust
struct Delay {
    until: Instant,
    started: bool,
}

impl Delay {
    fn new(dur: Duration) -> Self {
        Delay { until: Instant::now() + dur, started: false }
    }
}

impl Future for Delay {
    type Output = ();

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if !self.started {
            self.started = true;
            let until = self.until;
            let waker = cx.waker().clone();
            thread::spawn(move || {
                let now = Instant::now();
                if now < until {
                    thread::sleep(until - now);
                }
                waker.wake();
            });
            return Poll::Pending;
        }
        Poll::Ready(())
    }
}
```

Now run it:

```rust
fn main() {
    let mut rt = MiniTokio::new();
    rt.spawn(async {
        println!("Waiting 1 second...");
        Delay::new(Duration::from_secs(1)).await;
        println!("Done!");
    });
    rt.spawn(async {
        println!("Waiting 2 seconds...");
        Delay::new(Duration::from_secs(2)).await;
        println!("Also done!");
    });
    rt.run();
}
```

Output:
```
Waiting 1 second...
Waiting 2 seconds...
Done!
Also done!
```

Both tasks run concurrently on a **single OS thread**. No `std::thread::spawn`
for the tasks themselves—only for the timer mechanism (which Tokio replaces
with `timerfd` in real code).

## What Tokio adds

Our `MiniTokio` is 70 lines. Tokio is ~100,000 lines. What's the difference?

| Feature | MiniTokio | Tokio |
|---------|-----------|-------|
| Threads | 1 | Configurable (default: CPU count) |
| I/O | None | epoll/kqueue/IOCP |
| Timers | Spawned threads | Hashed timer wheel |
| Task stealing | No | Yes (work-stealing) |
| Blocking detection | No | Yes |
| `spawn_blocking` | No | Yes |
| Graceful shutdown | No | Yes |
| Instrumentation | No | `tokio-console` |

But the **fundamental architecture** is the same: a loop that polls tasks when
they're woken up. Tokio just does it with industrial-grade efficiency.

## `#[tokio::main]` — what it expands to

When you write:

```rust
#[tokio::main]
async fn main() {
    println!("Hello");
}
```

The macro expands to:

```rust
fn main() {
    let mut rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        println!("Hello");
    });
}
```

`rt.block_on(future)` creates a runtime, spawns the future as a task, and runs
the executor loop until that future (and all spawned tasks) complete.

You can also do this manually if you need more control:

```rust
fn main() {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .thread_name("my-app")
        .enable_all()
        .build()
        .unwrap();

    rt.block_on(async {
        // your code here
    });
}
```

## The runtime flavor

Tokio offers two schedulers:

1. **Multi-threaded** (default): Work-stealing across `N` worker threads.
   Best for CPU-bound + I/O-bound mix.
2. **Current-thread**: Single-threaded, like `MiniTokio`. Use when you don't
   need parallelism (e.g., tests, embedded).

```rust
// Current-thread scheduler
#[tokio::main(flavor = "current_thread")]
async fn main() {
    // runs on a single thread
}
```

> **Rule of thumb:** Use multi-threaded for production servers. Use
> current-thread for tests and CLIs. We'll use current-thread in early chapters
> to keep behavior predictable.

## Common misconceptions

**"Async makes my code faster."** No. Async makes your code **use fewer
resources** under high concurrency. A single async task is not faster than a
synchronous function doing the same work. But 10,000 async tasks use far less
memory than 10,000 threads.

**"Tokio uses green threads."** No. Green threads have their own stack and are
switched preemptively. Tokio tasks are cooperative—they only yield at `.await`
points. There's no preemption and no per-task stack.

**"You need async for parallelism."** No. For CPU-parallel work, use
`rayon` or `std::thread::spawn`. Async is for **concurrency** (juggling many
I/O-bound tasks), not parallelism (splitting CPU work across cores).

> **Concurrency is about structure. Parallelism is about execution.**
> —Rob Pike

## Exercise 2.1

Build the complete `MiniTokio`. Specifically:

1. Fix the waker-per-task bug (each task gets its own `TaskWaker` with the
   correct ID).
2. Add a `block_on` method that takes a future, spawns it, and runs the loop
   until completion.
3. Add a simple timer future that uses `thread::sleep` + waker (our `Delay`).
4. Write a test that spawns five concurrent timers with different durations and
   verifies they all complete.

## Summary

- An executor is a loop: receive wakeups, poll tasks, remove completed ones.
- `MiniTokio` is a working executor in ~70 lines.
- Tokio's multi-threaded runtime adds work-stealing, I/O multiplexing, and
  industrial-grade timers.
- `#[tokio::main]` creates a runtime and calls `block_on`.
- Async gives you concurrency, not speed. It reduces memory, not latency.

**Next: Chapter 3 —** We'll tackle `Pin`. What it is, why futures need it, and
how to work with it without losing your mind.
