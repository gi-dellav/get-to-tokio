# Chapter 6 — Shared State

Your server needs state—a database connection pool, a cache, a counter. In
synchronous Rust, you'd use `Arc<Mutex<T>>`. In async Rust, you... use
`Arc<Mutex<T>>`.

But there's one rule you must never break. Let's state it up front:

> **Never hold a `MutexGuard` across an `.await` point.**

If you remember nothing else from this chapter, remember that.

## Why `Arc<Mutex<T>>` is the default

The standard library's `std::sync::Mutex` is fast, well-optimized, and the
right choice for **most** async shared state. Since async tasks are scheduled
on a thread pool, `std::sync::Mutex` works perfectly—tasks on the same thread
don't conflict, and tasks on different threads get proper synchronization.

```rust
use std::sync::{Arc, Mutex};

#[tokio::main]
async fn main() {
    let counter = Arc::new(Mutex::new(0u64));

    let mut handles = vec![];
    for _ in 0..10 {
        let counter = counter.clone();
        handles.push(tokio::spawn(async move {
            let mut guard = counter.lock().unwrap();
            *guard += 1;
            // guard dropped here — BEFORE any .await
        }));
    }

    for h in handles {
        h.await.unwrap();
    }

    println!("Counter: {}", *counter.lock().unwrap());
}
```

This works because the lock is held only momentarily—never across a yield
point.

## The deadly trap

```rust
async fn dangerous(counter: Arc<Mutex<i32>>) {
    let mut guard = counter.lock().unwrap();
    *guard += 1;
    tokio::time::sleep(Duration::from_secs(1)).await;  // DEADLOCK (probably)
    *guard += 1;
}
```

What's wrong? The task holds the lock while sleeping. Other tasks that need the
lock are blocked. But wait—is it really a deadlock?

With `std::sync::Mutex`: if two tasks happen to be on the same worker thread,
task A holds the lock and sleeps, task B tries to lock and **blocks the OS
thread**. Task A can never resume because the thread is blocked. Deadlock.

With `tokio::sync::Mutex`: task A holds the lock and sleeps. Task B tries to
lock and `.await`s the lock. Task A eventually wakes and releases. **No
deadlock, but terrible throughput**—you've serialized all access through a
single lock, defeating the purpose of async concurrency.

The fix: drop the guard before `.await`:

```rust
async fn safe(counter: Arc<Mutex<i32>>) {
    {
        let mut guard = counter.lock().unwrap();
        *guard += 1;
    }  // guard dropped
    tokio::time::sleep(Duration::from_secs(1)).await;
    {
        let mut guard = counter.lock().unwrap();
        *guard += 1;
    }
}
```

## `tokio::sync::Mutex` — when to use it

The Tokio mutex is designed for a specific case: **you must hold the lock
across an `.await` point, and the lock contention is low.**

```rust
use tokio::sync::Mutex;

async fn ok_case(mutex: &Mutex<ConnectionPool>) {
    let mut pool = mutex.lock().await;
    let conn = pool.get_connection().await?;  // this .await is OK
    conn.execute("SELECT 1").await?;
}
```

Here, `get_connection()` might need to wait for a connection to become
available. Holding the mutex across that `.await` is fine because:
- Contention is low (only one task at a time checks out a connection).
- The lock is held briefly (just long enough to get a connection).

> **Rule of thumb:** Use `std::sync::Mutex`. Switch to `tokio::sync::Mutex`
> only if profiling shows contention *and* you must hold the lock across
> `.await`. This is rare.

## The `Send` problem with `MutexGuard`

`std::sync::MutexGuard` is **not** `Send`. This means a task holding a guard
cannot be moved to another thread:

```rust
async fn not_send(data: Arc<Mutex<i32>>) {
    let guard = data.lock().unwrap();
    do_something().await;  // COMPILE ERROR: MutexGuard is not Send
}
```

The compiler catches this. The fix, as always: drop the guard before `.await`.

## Mutex sharding

If you have high contention on a single mutex, **shard** it:

```rust
use std::sync::{Arc, Mutex};
use std::collections::hash_map::DefaultHasher;
use std::hash::{Hash, Hasher};

struct ShardedCache {
    shards: Vec<Arc<Mutex<HashMap<u64, String>>>>,
}

impl ShardedCache {
    fn new(num_shards: usize) -> Self {
        let mut shards = Vec::with_capacity(num_shards);
        for _ in 0..num_shards {
            shards.push(Arc::new(Mutex::new(HashMap::new())));
        }
        ShardedCache { shards }
    }

    fn shard_for(&self, key: u64) -> &Arc<Mutex<HashMap<u64, String>>> {
        &self.shards[(key as usize) % self.shards.len()]
    }

    fn get(&self, key: u64) -> Option<String> {
        self.shard_for(key).lock().unwrap().get(&key).cloned()
    }

    fn set(&self, key: u64, value: String) {
        self.shard_for(key).lock().unwrap().insert(key, value);
    }
}
```

Each shard is independently lockable. With `N` shards, you get `N`-way
concurrency. The `dashmap` crate provides this pattern out of the box.

## `RwLock` patterns

`std::sync::RwLock` and `tokio::sync::RwLock` let many readers access data at
once, while writes are exclusive:

```rust
use std::sync::{Arc, RwLock};

let data = Arc::new(RwLock::new(vec![1, 2, 3]));

// Many concurrent readers
for _ in 0..10 {
    let data = data.clone();
    tokio::spawn(async move {
        let vec = data.read().unwrap();
        println!("Read: {:?}", *vec);
        // read guard dropped
        tokio::time::sleep(Duration::from_millis(10)).await;
    });
}

// Occasional writer
let data = data.clone();
tokio::spawn(async move {
    let mut vec = data.write().unwrap();
    vec.push(4);
    // write guard dropped
    tokio::time::sleep(Duration::from_millis(10)).await;
});
```

Same rule applies: don't hold `RwLockReadGuard` or `RwLockWriteGuard` across
`.await` with `std::sync::RwLock`. With `tokio::sync::RwLock`, you *can*
hold a read guard across `.await` (but avoid holding write guards for long).

## `OnceCell` / `OnceLock` for lazy initialization

```rust
use std::sync::OnceLock;

static CONFIG: OnceLock<Config> = OnceLock::new();

fn get_config() -> &'static Config {
    CONFIG.get_or_init(|| {
        // Expensive initialization, run only once
        Config::load_from_file()
    })
}
```

`OnceLock` is perfect for lazily initialized, immutable-once-set state. No
mutex needed after initialization.

## Exercise 6.1: Concurrent key-value store

Build a key-value store server:
1. Use `Arc<Mutex<HashMap<String, String>>>` for storage.
2. Accept `GET key` and `SET key value` commands (plain text over TCP).
3. Use mutex sharding (4 shards) to reduce contention.
4. Add a `STATS` command that returns the number of keys across all shards.
5. Test with multiple concurrent clients.

## Exercise 6.2: Intentional deadlock

Write a program that:
1. Has two `Arc<Mutex<i32>>`.
2. Task A: locks mutex1, sleeps 100ms (async sleep), tries to lock mutex2.
3. Task B: locks mutex2, sleeps 100ms (async sleep), tries to lock mutex1.
4. Observe the deadlock.
5. Fix it with consistent lock ordering.

## Summary

- Use `std::sync::Mutex` for most async shared state.
- Never hold a `MutexGuard` across `.await` (the compiler helps enforce this
  via `Send`).
- `tokio::sync::Mutex` is for when you must hold the lock across `.await`
  (rare).
- Shard mutexes for high concurrency.
- `RwLock` for read-heavy workloads.
- `OnceLock` for lazy one-time initialization.

**Next: Chapter 7 —** Channels. The other half of shared state: communication
between tasks without shared memory.
