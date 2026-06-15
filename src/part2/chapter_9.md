# Chapter 9 — `select!`: Racing Futures

Sometimes you need to wait for *any* of several things to happen, not *all* of
them. That's `tokio::select!`. It's the async equivalent of "whichever comes
first."

## Basic syntax

```rust
tokio::select! {
    result = future1 => {
        // handle when future1 completes
    }
    result = future2 => {
        // handle when future2 completes
    }
}
```

When one branch completes, **the other is immediately cancelled** (its future
is dropped). Selection is *biased*: if multiple branches are ready, the first
listed wins.

### First example

```rust
use tokio::time::{sleep, Duration};

#[tokio::main]
async fn main() {
    tokio::select! {
        _ = sleep(Duration::from_secs(1)) => {
            println!("One second passed");
        }
        _ = sleep(Duration::from_secs(2)) => {
            println!("Two seconds passed");
        }
    }
}
// Prints "One second passed" — the 2-second sleep is cancelled
```

## Cancellation: the key insight

`select!` drops the **losing** futures when the winning branch completes. This
is the foundation of cancellation in Tokio:

```rust
async fn action() {
    loop {
        tokio::select! {
            _ = sleep(Duration::from_secs(10)) => {
                println!("Work complete (timed out)");
                break;
            }
            result = do_work() => {
                println!("Work complete: {:?}", result);
                break;
            }
        }
    }
}
```

If `do_work()` finishes first, the sleep is cancelled. If the sleep finishes
first, `do_work()` is cancelled. Either way, we break the loop.

> **Cancellation is cooperative.** Dropping a future stops it at the next
> `.await` point, not mid-instruction. If `do_work()` is in the middle of a
> CPU-bound loop without `.await`, it won't be interrupted until it yields.

## Pattern matching in branches

```rust
tokio::select! {
    msg = rx.recv() => {
        match msg {
            Some(m) => handle_message(m).await,
            None => {
                println!("Channel closed");
                return;
            }
        }
    }
    _ = sleep(Duration::from_secs(5)) => {
        println!("Timeout waiting for message");
    }
}
```

## The `else` branch

`select!` supports an `else` branch for when **no branch can make progress**
(all futures are "completed" at the same time):

```rust
tokio::select! {
    _ = sleep(Duration::from_secs(1)) => {
        println!("Timer fired");
    }
    else => {
        println!("No timer to wait for");
    }
}
```

This is useful with the `if` precondition (see below).

## Branch preconditions with `if`

```rust
let mut done = false;

tokio::select! {
    _ = sleep(Duration::from_secs(1)), if !done => {
        println!("Timer fired (first time)");
        done = true;
    }
    _ = sleep(Duration::from_secs(2)) => {
        println!("Two seconds passed");
    }
}
```

The `if !done` on the first branch means: "only poll this branch if `done` is
false." After the first timer fires and sets `done = true`, subsequent
iterations skip that branch.

## Looping with `select!`

You'll often use `select!` inside a loop:

```rust
async fn accept_loop(listener: TcpListener) {
    loop {
        let (stream, addr) = listener.accept().await.unwrap();
        tokio::spawn(handle(stream));
    }
}

// With graceful shutdown
async fn accept_with_shutdown(listener: TcpListener, token: CancellationToken) {
    loop {
        tokio::select! {
            result = listener.accept() => {
                let (stream, addr) = result.unwrap();
                tokio::spawn(handle(stream));
            }
            _ = token.cancelled() => {
                println!("Shutdown signal received");
                return;
            }
        }
    }
}
```

## `select!` vs `spawn`

| `select!` | `tokio::spawn` |
|-----------|----------------|
| Same-task concurrency | Multi-task concurrency |
| No `Send` bound | Requires `Send + 'static` |
| Cancellation via drop | Cancellation via `abort()` or `CancellationToken` |
| Borrows from surrounding scope OK | Must own all data |

If two things naturally belong to the same task (e.g., a read timeout and the
read itself), use `select!`. If they're independent (e.g., two separate TCP
connections), spawn separate tasks.

## Borrowing rules in `select!`

```rust
let mut data = vec![1, 2, 3];

tokio::select! {
    _ = async {
        data.push(4);  // borrows data mutably
        sleep(Duration::from_millis(10)).await;
    } => {}
    _ = async {
        println!("len: {}", data.len());  // ERROR: also borrows data
    } => {}
}
```

The borrow checker sees both branches as potentially accessing `data`
simultaneously. The fix: restructure so only one branch borrows, or clone.

```rust
let mut data = vec![1, 2, 3];

tokio::select! {
    _ = async {
        data.push(4);
        sleep(Duration::from_millis(10)).await;
    } => {}
    _ = sleep(Duration::from_millis(5)) => {
        // This branch doesn't touch data
    }
}
```

## Resuming operations across iterations

A subtle issue: `select!` owns the futures it polls. If a branch is `Pending`,
the future is dropped and recreated on the next loop iteration. For "one-shot"
operations like `sleep`, this is fine. But for stateful operations, you need to
persist the future:

```rust
// BAD: action() restarts every time the sleep branch wins
let mut count = 0;
loop {
    tokio::select! {
        _ = sleep(Duration::from_millis(100)) => {
            count += 1;
            println!("Tick {}", count);
        }
        result = action() => {
            println!("Action done: {:?}", result);
            break;
        }
    }
}
```

Here, every time the sleep branch fires, `action()` is dropped and recreated on
the next iteration. If `action()` does expensive setup, this is wasteful.

```rust
// GOOD: persist the action future across iterations
use std::pin::Pin;

let action_future = Box::pin(action());  // heap-allocated, pinned

loop {
    tokio::select! {
        _ = sleep(Duration::from_millis(100)) => {
            count += 1;
            println!("Tick {}", count);
        }
        result = &mut action_future => {
            println!("Action done: {:?}", result);
            break;
        }
    }
}
```

> We `Box::pin` the future so it stays at a fixed memory location across loop
> iterations. The borrow in `&mut action_future` is short-lived (just the
> `select!` call).

## Timeout pattern

```rust
use tokio::time::timeout;

match timeout(Duration::from_secs(5), do_slow_work()).await {
    Ok(result) => println!("Work done: {:?}", result),
    Err(_) => println!("Work timed out!"),
}
```

`timeout` is a future that wraps another future. If the inner future completes
within the duration, you get `Ok(result)`. Otherwise, you get `Err(Elapsed)` and
the inner future is cancelled.

## Exercise 9.1: Graceful shutdown with `select!`

Build a server that:
1. Accepts TCP connections.
2. Each connection echoes data back.
3. On Ctrl+C, stops accepting new connections.
4. Waits up to 5 seconds for existing connections to finish.
5. Force-closes remaining connections after 5 seconds.

## Exercise 9.2: Race two sources

Write a program that:
1. Reads from two different TCP listeners on different ports.
2. Whichever receives data first, echoes it and restarts.
3. Uses `select!` in a loop with `Box::pin` for the accept futures.

## Summary

- `select!` races futures. Winner completes, loser is cancelled.
- Cancellation is cooperative—futures stop at their next `.await`.
- Use `if` preconditions to enable/disable branches.
- `Box::pin` lets you persist futures across loop iterations.
- `select!` is for same-task concurrency; `spawn` is for multi-task.
- `timeout` is the simplest use of `select!`.

**Next: Chapter 10 —** Streams: async iterators that produce many values over
time.
