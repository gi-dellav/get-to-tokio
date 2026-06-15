# Chapter 7 — Channels: Message Passing

"Do not communicate by sharing memory; instead, share memory by
communicating." —Go proverb, but it applies to async Rust too.

Channels let tasks send messages to each other. They're the building blocks of
the **actor pattern**, request/response flows, and any kind of coordination
between concurrent tasks.

Tokio provides four channel types. Let's go through each with its use case.

## `mpsc` — the workhorse

Multi-producer, single-consumer. One task receives; many tasks can send.

```rust
use tokio::sync::mpsc;

#[tokio::main]
async fn main() {
    let (tx, mut rx) = mpsc::channel(32);  // buffer size 32

    // Spawn 3 producers
    for i in 0..3 {
        let tx = tx.clone();
        tokio::spawn(async move {
            for j in 0..5 {
                tx.send(format!("producer {}: message {}", i, j)).await.unwrap();
            }
        });
    }
    drop(tx);  // drop the original sender so the receiver knows to stop

    // Consumer
    while let Some(msg) = rx.recv().await {
        println!("Got: {}", msg);
    }
}
```

Key points:
- `tx.send(msg).await` returns an error if the receiver has been dropped.
- `rx.recv().await` returns `None` when all senders have been dropped.
- `drop(tx)` on the *last* sender closes the channel. Without this, `rx.recv()`
  waits forever.
- The buffer size (`32`) provides bounded backpressure. When the buffer is
  full, `send` yields until there's space.

### Bounded vs unbounded

```rust
let (tx, rx) = mpsc::channel(32);        // bounded: backpressure at 32
let (tx, rx) = mpsc::unbounded_channel(); // unbounded: never blocks send
```

**Always use bounded channels in production.** Unbounded channels allow a fast
producer to fill memory without limit. The buffer size is a knob: small = more
backpressure, large = more buffering.

> **Rule of thumb:** Start with a buffer of 32 or 64. Tune based on
> benchmarks.

## `oneshot` — request/response

Single-producer, single-consumer. Exactly one message. Perfect for
request-response patterns.

```rust
use tokio::sync::oneshot;

// Spawn a task and send back the result
let (tx, rx) = oneshot::channel();

tokio::spawn(async move {
    let result = do_expensive_work().await;
    let _ = tx.send(result);  // send Result to the waiter
});

// Wait for the result
let result = rx.await.unwrap();
```

### Embedding `oneshot::Sender` in commands

This is the classic **actor pattern** in Tokio:

```rust
enum DbCommand {
    Get {
        key: String,
        reply_to: oneshot::Sender<Option<String>>,
    },
    Set {
        key: String,
        value: String,
        reply_to: oneshot::Sender<()>,
    },
}

async fn db_actor(mut rx: mpsc::Receiver<DbCommand>) {
    let mut data = std::collections::HashMap::new();
    while let Some(cmd) = rx.recv().await {
        match cmd {
            DbCommand::Get { key, reply_to } => {
                let value = data.get(&key).cloned();
                let _ = reply_to.send(value);
            }
            DbCommand::Set { key, value, reply_to } => {
                data.insert(key, value);
                let _ = reply_to.send(());
            }
        }
    }
}
```

The caller:

```rust
let (tx, rx) = mpsc::channel(32);
tokio::spawn(db_actor(rx));

// Get a value
let (reply_tx, reply_rx) = oneshot::channel();
tx.send(DbCommand::Get {
    key: "hello".into(),
    reply_to: reply_tx,
}).await.unwrap();
let value = reply_rx.await.unwrap();
```

The actor pattern is powerful because:
- Only the actor task accesses the mutable state (no mutex needed!).
- All communication is through channels (type-checked at compile time).
- The actor can process requests sequentially, simplifying reasoning.

## `broadcast` — pub/sub

Single-producer (well, multi-producer if you clone the sender), multi-consumer.
Every consumer sees every message.

```rust
use tokio::sync::broadcast;

let (tx, _) = broadcast::channel(16);  // buffer 16

// Spawn subscribers
for i in 0..3 {
    let mut rx = tx.subscribe();
    tokio::spawn(async move {
        while let Ok(msg) = rx.recv().await {
            println!("Subscriber {} got: {}", i, msg);
        }
    });
}

// Publish
for i in 0..5 {
    tx.send(i).unwrap();
}
```

Key points:
- `tx.subscribe()` creates a new receiver. It only receives messages sent
  *after* the subscription.
- If a receiver is slow and the buffer fills, the **oldest messages are
  dropped**. `rx.recv()` returns `RecvError::Lagged(n)` to indicate `n`
  messages were skipped.
- `tx.send()` returns an error if there are no active receivers.

> **Use broadcast for:** Configuration changes pushed to all workers, chat
> messages, event notification.

## `watch` — latest-value-only

Single-producer, multi-consumer. Only the **latest** value is kept. Old values
are immediately overwritten.

```rust
use tokio::sync::watch;

let (tx, mut rx) = watch::channel(0u64);

// Spawn a watcher
let mut rx2 = tx.subscribe();
tokio::spawn(async move {
    while rx2.changed().await.is_ok() {
        println!("New value: {}", *rx2.borrow());
    }
});

// Update the value
for i in 1..=5 {
    tx.send(i).unwrap();
    tokio::time::sleep(Duration::from_millis(10)).await;
}
```

Key points:
- `tx.send(value)` overwrites the previous value. No history.
- `rx.changed().await` waits for a change. Returns `Err` if the sender is
  dropped.
- `rx.borrow()` gives a reference to the current value. The reference is
  released when the returned `Ref` is dropped.
- `rx.borrow_and_update()` marks the value as "seen" so `changed()` won't
  return until the next update.

> **Use `watch` for:** Configuration that should always be current, leader
> election results, health status.

## Choosing a channel

| Channel | Producers | Consumers | Buffering | Use case |
|---------|-----------|-----------|-----------|----------|
| `mpsc` | Many | One | Bounded ring | Work queue, actor mailbox |
| `oneshot` | One | One | One message | Request/response |
| `broadcast` | One (or multi) | Many | Bounded ring | Pub/sub, notifications |
| `watch` | One | Many | Latest only | Configuration, status |

## The actor pattern, formalized

An actor is a spawned task that owns some state and communicates only via
channels. Here's a template:

```rust
use tokio::sync::{mpsc, oneshot};

// 1. Define messages
enum Message {
    Increment { reply: oneshot::Sender<u64> },
    Decrement { reply: oneshot::Sender<u64> },
    Get { reply: oneshot::Sender<u64> },
}

// 2. Spawn the actor
fn spawn_counter() -> mpsc::Sender<Message> {
    let (tx, mut rx) = mpsc::channel(32);
    tokio::spawn(async move {
        let mut count = 0u64;
        while let Some(msg) = rx.recv().await {
            match msg {
                Message::Increment { reply } => {
                    count += 1;
                    let _ = reply.send(count);
                }
                Message::Decrement { reply } => {
                    count = count.saturating_sub(1);
                    let _ = reply.send(count);
                }
                Message::Get { reply } => {
                    let _ = reply.send(count);
                }
            }
        }
    });
    tx
}

// 3. Use it
async fn use_counter(tx: &mpsc::Sender<Message>) {
    let (reply_tx, reply_rx) = oneshot::channel();
    tx.send(Message::Increment { reply: reply_tx }).await.unwrap();
    let count = reply_rx.await.unwrap();
    println!("Count: {}", count);
}
```

> The actor pattern eliminates mutexes entirely. Each actor owns its state
> exclusively. This is a powerful architectural pattern for complex concurrent
> applications.

## Exercise 7.1: Redis connection manager

Build a connection manager actor for a Redis client:
1. The actor holds a `TcpStream` connected to Redis.
2. Message types: `Execute(command: String, reply: oneshot::Sender<String>)`.
3. The actor sends the command, reads the response, and sends it back.
4. Support pipelining: buffer commands before flushing.
5. Handle reconnection when the connection drops.

## Exercise 7.2: Broadcast chat server

Build a chat server:
1. Each TCP connection sends lines to a broadcast channel.
2. Every connected client receives every message (with sender prefix).
3. When a client disconnects, broadcast "[user left]".
4. Use `broadcast::channel` for message distribution.
5. Handle `Lagged` errors (client can't keep up—disconnect them).

## Summary

- `mpsc`: Work queues and actor mailboxes. Bounded for backpressure.
- `oneshot`: Request/response. Embed `Sender` in your command enum.
- `broadcast`: Fan-out to all subscribers. Slow consumers get skipped.
- `watch`: Latest-value-only for configuration and status.
- The actor pattern uses channels to own state without mutexes.

**Next: Chapter 8 —** I/O deep dive. Framing, buffering, and turning bytes into
meaningful messages.
