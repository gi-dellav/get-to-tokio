# Chapter 12 — Timers, Intervals, and Timeouts

Time is the silent killer of reliability. Every operation that waits for
something external should have a deadline. Tokio's timer utilities make this
straightforward.

## `tokio::time::sleep`

The async replacement for `std::thread::sleep`:

```rust
tokio::time::sleep(Duration::from_secs(1)).await;
println!("One second later");
```

It yields the task and re-wakes it when the duration elapses. It does **not**
block the worker thread.

```rust
// BAD: blocks the worker thread
std::thread::sleep(Duration::from_secs(1));

// GOOD: yields and allows other tasks to run
tokio::time::sleep(Duration::from_secs(1)).await;
```

## `tokio::time::timeout`

Race a future against the clock:

```rust
use tokio::time::{timeout, Duration};

match timeout(Duration::from_secs(5), fetch_data()).await {
    Ok(Ok(data)) => println!("Got data: {:?}", data),
    Ok(Err(e)) => println!("Request failed: {}", e),
    Err(_elapsed) => println!("Timeout after 5 seconds"),
}
```

`timeout` wraps a future. If the inner future doesn't complete within the
duration, it returns `Err(Elapsed)` and **the inner future is cancelled**.

> This is the single most important pattern in network programming. **Every
> network call should have a timeout.**

## `tokio::time::timeout_at`

Like `timeout`, but with an absolute deadline:

```rust
let deadline = tokio::time::Instant::now() + Duration::from_secs(10);
match timeout_at(deadline, do_work()).await {
    Ok(result) => println!("Done in time: {:?}", result),
    Err(_) => println!("Missed the deadline"),
}
```

## `tokio::time::interval`

Do something repeatedly at a fixed cadence:

```rust
let mut interval = tokio::time::interval(Duration::from_secs(1));

for _ in 0..5 {
    interval.tick().await;
    println!("Tick");
}
```

`interval.tick()` returns a future that completes at the next tick. The first
tick fires immediately (the interval starts when created). To delay the first
tick:

```rust
let mut interval = tokio::time::interval(Duration::from_secs(1));
interval.tick().await;  // first tick (immediate)
interval.tick().await;  // second tick (after 1 second from creation)
```

For a delayed first tick, use `sleep` then the interval, or use
`tokio::time::interval_at`.

### Missed ticks

If your work between ticks takes longer than the interval period, ticks are
**skipped** by default (only the latest tick is kept):

```rust
let mut interval = tokio::time::interval(Duration::from_millis(100));

loop {
    interval.tick().await;
    tokio::time::sleep(Duration::from_millis(300)).await;  // work
    // Only every 3rd tick fires (the rest are skipped)
}
```

You can change this behavior:

```rust
use tokio::time::MissedTickBehavior;

interval.set_missed_tick_behavior(MissedTickBehavior::Delay);
// Now: if work is late, the next tick is delayed to maintain spacing
// Result: ticks at 300ms, 400ms, 500ms... (sliding)

interval.set_missed_tick_behavior(MissedTickBehavior::Skip);
// Now: if work is late, intermediate missed ticks are fired immediately
// Result: bursts of ticks to catch up (use with caution)
```

## Putting it all together: a rate-limited retry loop

```rust
use tokio::time::{sleep, timeout, Duration, Instant};

async fn call_with_retry<F, Fut, T, E>(
    mut f: F,
    max_retries: usize,
    base_delay: Duration,
    overall_timeout: Duration,
) -> Result<T, E>
where
    F: FnMut() -> Fut,
    Fut: Future<Output = Result<T, E>>,
{
    let deadline = Instant::now() + overall_timeout;

    for attempt in 0..=max_retries {
        let remaining = deadline - Instant::now();
        if remaining.is_zero() {
            break;
        }

        match timeout(remaining, f()).await {
            Ok(Ok(result)) => return Ok(result),
            Ok(Err(e)) if attempt == max_retries => return Err(e),
            Ok(Err(_)) | Err(_) => {
                // Exponential backoff
                let delay = base_delay * 2u32.pow(attempt as u32);
                let delay = delay.min(Duration::from_secs(30));  // cap at 30s
                sleep(delay).await;
            }
        }
    }

    // This branch should be unreachable due to the deadline check above
    unreachable!()
}
```

Usage:

```rust
let result = call_with_retry(
    || async { reqwest::get("https://api.example.com/data").await },
    3,
    Duration::from_millis(100),
    Duration::from_secs(30),
).await;
```

## Graceful shutdown with timers

Remember our graceful shutdown pattern from Chapter 5? Here it is with timeouts:

```rust
use tokio::net::TcpListener;
use tokio::task::JoinSet;
use tokio::time::{timeout, Duration};
use tokio_util::sync::CancellationToken;

async fn server_with_shutdown(listener: TcpListener, token: CancellationToken) {
    let mut connections = JoinSet::new();

    loop {
        tokio::select! {
            result = listener.accept() => {
                let (stream, addr) = result.unwrap();
                let token = token.clone();
                connections.spawn(async move {
                    tokio::select! {
                        _ = handle_connection(stream) => {}
                        _ = token.cancelled() => {
                            // Server is shutting down; finish up
                        }
                    }
                });
            }
            _ = token.cancelled() => {
                println!("Shutting down...");
                // Give connections 5 seconds to drain
                let drain_timeout = Duration::from_secs(5);
                let drain_deadline = tokio::time::Instant::now() + drain_timeout;

                while let Some(_) = timeout(
                    drain_deadline - tokio::time::Instant::now(),
                    connections.join_next(),
                ).await.ok().flatten()
                {
                    // Connection finished in time
                }
                // Any remaining connections are dropped (JoinSet is dropped here)
                println!("Shutdown complete");
                return;
            }
        }
    }
}
```

This pattern ensures:
1. No new connections accepted after shutdown signal.
2. Existing connections get 5 seconds to complete.
3. Any stragglers are force-cancelled.

## Exercise 12.1: Health check server

Build a tiny HTTP health check server:
1. Listens on port 9090.
2. Returns `200 OK` for `GET /health`.
3. Tracks "last successful health check time."
4. Every 10 seconds, checks a downstream dependency.
5. If the downstream has been unhealthy for > 30 seconds, `/health` returns
   `503 Service Unavailable`.
6. Use `interval` for periodic checks and `Instant` for timestamp tracking.

## Exercise 12.2: Rate limiter

Implement a token-bucket rate limiter:
1. A bucket has `capacity` tokens, refilled at `rate` tokens per second.
2. `acquire()` returns a future that completes when a token is available.
3. If no tokens, sleeps until enough have refilled.
4. Test with concurrent tasks requesting tokens at different rates.

Hint: Use `tokio::time::Instant` for precise timing and `sleep` for waiting.

## Summary

- `sleep`: async delay; never `std::thread::sleep` inside async.
- `timeout`: race any future against a clock. Use it on all network calls.
- `interval`: periodic work. Handle missed ticks explicitly.
- Combine timeouts with retries for resilient network code.
- Graceful shutdown: `select!` on `CancellationToken` + drain timeout.

**End of Part II.** You now understand the Tokio runtime from the ground up.
The next three chapters are about Tower—the `Service` abstraction that powers
reusable middleware across the entire ecosystem.

**Next: Chapter 13 —** Inventing the `Service` trait. Why it exists, what
problem it solves, and how it's fundamentally different from a simple
`Fn(Request) -> Response`.
