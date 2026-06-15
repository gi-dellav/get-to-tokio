# Chapter 13 — Inventing the `Service` Trait

Tower's `Service` trait is the most important abstraction you've never heard
of. If Tokio is the engine, Tower is the transmission—it's how components
compose.

Let's start from first principles and see *why* this trait exists.

## The problem: `Fn(Request) -> Response` isn't enough

A naive approach to handling HTTP requests:

```rust
fn handle_request(req: Request) -> Response {
    // do stuff
    Response::ok()
}
```

Problems:
1. **No asynchrony.** Real work involves I/O, which must be async.
2. **No backpressure.** What if we're overloaded? The function always accepts.
3. **No middleware composition.** How do you add timeout, retry, rate-limiting
   to *any* handler?

The obvious fix:

```rust
async fn handle_request(req: Request) -> Response {
    // async work
    Response::ok()
}
```

Better, but still doesn't address backpressure or composition. Enter Tower.

## The `Service` trait

```rust
use std::future::Future;

pub trait Service<Request> {
    type Response;
    type Error;
    type Future: Future<Output = Result<Self::Response, Self::Error>>;

    fn poll_ready(
        &self,
        cx: &mut Context<'_>,
    ) -> Poll<Result<(), Self::Error>>;

    fn call(&self, req: Request) -> Self::Future;
}
```

Wait—what's `poll_ready` doing there? And why `&self` (shared reference), not
`&mut self`?

### `poll_ready`: backpressure and load shedding

Before calling `call()`, the caller must ask "are you ready to accept a
request?" by polling `poll_ready()`. If the service returns `Pending`, the
caller should wait (and arrange a wakeup via the waker).

This enables:
- **Rate limiting:** Return `Pending` when budget exhausted, wake when tokens
  refill.
- **Concurrency limiting:** `Pending` when too many in-flight requests.
- **Load shedding:** Return `Err(Overloaded)` to reject rather than queue
  forever.
- **Connection pooling:** `Pending` until a connection frees up.

### `&self` (not `&mut self`)

Services are shared. Multiple callers can hold references to the same service
and call `poll_ready` / `call` concurrently. This is why `Service` requires
`Clone` or `&self`—the service is typically wrapped in an `Arc` or `Buffer`.

### The full calling convention

```rust
// 1. Wait until the service is ready
service.ready().await?;

// 2. Call it
let response = service.call(request).await?;
```

The `ready()` method (from `ServiceExt`) loops on `poll_ready` until it returns
`Ready`. You can also poll `poll_ready` directly if you need manual control
(e.g., in custom middleware).

## Why not just `async fn call(&self, req: Request) -> Response`?

Because `async fn` in traits wasn't stable when Tower was designed (it is now,
in nightly). But more fundamentally, `poll_ready` adds a **precondition** that
the simple signature doesn't express.

Think of `poll_ready` as acquiring a **permit** to send a request. In a
connection pool, acquiring a permit means reserving a connection. In a rate
limiter, it means consuming a token. This permit-acquire step must be separate
from the `call` step.

> Without `poll_ready`, you'd have to combine "acquire permit" and "execute
> request" into a single future, which prevents composing services (a timeout
> layer can't timeout just the permit-acquire phase).

## `ServiceExt` — convenience methods

```rust
use tower::ServiceExt;

// ready() — wait until service is ready
service.ready().await?;

// oneshot(req) — ready + call in one step
let response = service.oneshot(request).await?;
```

`oneshot` is the most common entry point for request/response interactions:

```rust
let response = my_service.oneshot(request).await?;
```

It calls `ready()` then `call()` and returns the response.

## The simplest `Service`: a function

Here's a `Service` that wraps an `async fn`:

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use tower::Service;

#[derive(Clone)]
struct MyService;

impl Service<String> for MyService {
    type Response = String;
    type Error = std::convert::Infallible;
    type Future = Pin<Box<dyn Future<Output = Result<String, Infallible>> + Send>>;

    fn poll_ready(&self, _cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        // Always ready
        Poll::Ready(Ok(()))
    }

    fn call(&self, req: String) -> Self::Future {
        Box::pin(async move {
            Ok(format!("Echo: {}", req))
        })
    }
}
```

A few observations:
- `poll_ready` returns `Ready(Ok(()))` immediately—this service is always
  available.
- `call` boxes the response future. In production, you'd use a named future
  type to avoid allocation (with `pin-project`).
- `Infallible` means this service never returns an error.

## Type ergonomics: `BoxError`

Tower encourages using `Box<dyn Error + Send + Sync>` (aliased as `BoxError`)
for the `Error` type. This is because middleware needs to compose:

```rust
use tower::BoxError;

// Every service in the stack uses the same error type
impl Service<Request> for TimeoutService {
    type Response = Response;
    type Error = BoxError;  // can hold timeout errors, inner service errors, etc.
    // ...
}
```

In your own applications, you might prefer concrete error enums:

```rust
#[derive(Debug, thiserror::Error)]
enum AppError {
    #[error("timeout")]
    Timeout,
    #[error("database: {0}")]
    Database(#[from] sqlx::Error),
}

impl Service<Request> for MyService {
    type Error = AppError;
    // ...
}
```

But when composing Tower middleware from `tower` and `tower-http`, expect to
see `BoxError`.

## A worked example: `SqrtService`

Let's build a complete `Service` from scratch—one that computes square roots
via a remote procedure call:

```rust
use std::task::{Context, Poll};
use std::future::Future;
use std::pin::Pin;
use tower::Service;

#[derive(Clone)]
struct SqrtService {
    client: reqwest::Client,
    base_url: String,
}

impl SqrtService {
    fn new(base_url: String) -> Self {
        SqrtService {
            client: reqwest::Client::new(),
            base_url,
        }
    }
}

impl Service<f64> for SqrtService {
    type Response = f64;
    type Error = Box<dyn std::error::Error + Send + Sync>;
    type Future = Pin<Box<dyn Future<Output = Result<f64, Self::Error>> + Send>>;

    fn poll_ready(&self, _cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        Poll::Ready(Ok(()))
    }

    fn call(&self, x: f64) -> Self::Future {
        let client = self.client.clone();
        let url = format!("{}/sqrt?x={}", self.base_url, x);
        Box::pin(async move {
            let resp = client.get(&url).send().await?;
            let text = resp.text().await?;
            let result: f64 = text.parse()?;
            Ok(result)
        })
    }
}
```

Now anyone can use `SqrtService` through the generic `Service` interface:

```rust
let svc = SqrtService::new("http://localhost:8080".into());
let result = svc.oneshot(2.0).await.unwrap();
assert!((result - 1.414).abs() < 0.01);
```

## Exercise 13.1: Echo service

Write a `Service` that echoes back requests:
1. `Request` type: `String`.
2. `Response` type: `String`.
3. Always `poll_ready`.
4. Use a named future type (no `Box::pin` in `call`—use `async` block and a
   concrete return type).

## Exercise 13.2: Failing service

Write a `Service` that fails 50% of the time:
1. Use `rand` to flip a coin.
2. Return `Err("bad luck")` half the time.
3. This will be our test subject for retry middleware in Chapter 16.

## Summary

- `Service<Request>` has `poll_ready` (backpressure) and `call` (execute).
- `poll_ready` enables rate limiting, load shedding, concurrency control.
- `ServiceExt::oneshot` is `ready() + call()`.
- `BoxError` enables composing services with different error types.
- Prefer concrete error types in your own services; use `BoxError` when
  composing Tower middleware.

**Next: Chapter 14 —** Middleware as nested services. The onion model. Building
a timeout middleware from scratch.
