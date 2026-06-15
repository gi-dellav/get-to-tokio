# Chapter 16 — Tower's Built-in Middleware

Tower ships with a set of production-ready middleware. You've already seen a
few; this chapter is a reference tour. Every one of these is a `Service` that
wraps another `Service`, and each has a corresponding `Layer`.

## Timeout

```rust
use tower::timeout::{TimeoutLayer, Timeout};
use std::time::Duration;

let svc = ServiceBuilder::new()
    .layer(TimeoutLayer::new(Duration::from_secs(5)))
    .service(my_service);
```

Returns `Err(BoxError)` if the inner service doesn't respond within the
duration. **This should be on every network service you build.**

```rust
// Also available directly:
let timed = Timeout::new(my_service, Duration::from_secs(5));
```

## Retry

```rust
use tower::retry::{RetryLayer, Retry};

let svc = ServiceBuilder::new()
    .layer(RetryLayer::new(policy))
    .service(my_service);
```

The retry layer takes a **policy**—a value that decides whether to retry based
on the error and attempt count:

```rust
use tower::retry::Policy;
use std::future::Future;

#[derive(Clone)]
struct RetryOnError { max_attempts: usize }

impl<Req, Res, E> Policy<Req, Res, E> for RetryOnError {
    type Future = std::future::Ready<Self>;

    fn retry(&self, _req: &Req, result: Result<&Res, &E>) -> Option<Self::Future> {
        match result {
            Ok(_) => None,  // success: don't retry
            Err(_) if self.max_attempts > 1 => {
                Some(std::future::ready(RetryOnError {
                    max_attempts: self.max_attempts - 1,
                }))
            }
            Err(_) => None,  // exhausted retries
        }
    }

    fn clone_request(&self, req: &Req) -> Option<Req> {
        Some(req.clone())  // need to clone the request for retry
    }
}
```

> **Important:** Your request type must be `Clone` for retry to work (it needs
> to re-send the same request). Your policy must also be `Clone`.

### Budget-based retry

Tower also provides a `Budget` retry policy that prevents retry storms:

```rust
use tower::retry::budget::Budget;

let budget = Budget::new(10);  // allow 10 retries, regenerating over time
let svc = Retry::new(my_service, RetryOnError { max_attempts: 3 }, budget);
```

When the budget is exhausted, subsequent retries are rejected even if the
policy would allow them. This prevents cascading failures under load.

## Rate Limit

```rust
use tower::limit::rate::RateLimitLayer;

let svc = ServiceBuilder::new()
    .layer(RateLimitLayer::new(rate, capacity))
    .service(my_service);
```

- `rate`: permits per second (e.g., `10.0` = 10 requests/second).
- `capacity`: maximum burst size (e.g., `20` = up to 20 requests can be
  queued before backpressure kicks in).

When the rate limit is hit, `poll_ready` returns `Pending` until a permit is
available.

```rust
use tower::limit::rate::RateLimit;
use std::time::Duration;

let rate = RateLimit::new(
    my_service,
    tower::limit::rate::Rate::new(10, Duration::from_secs(1)),
);
```

## Concurrency Limit

```rust
use tower::limit::ConcurrencyLimitLayer;

let svc = ServiceBuilder::new()
    .layer(ConcurrencyLimitLayer::new(100))
    .service(my_service);
```

Limits the number of in-flight requests. `poll_ready` returns `Pending` when
`N` requests are currently being processed. When a request completes, a slot
opens and a waiting caller is woken.

> This is a **must-have** for production. Without it, a slow downstream can
> cause unbounded queuing and OOM.

## Load Shed

```rust
use tower::load_shed::LoadShedLayer;

let svc = ServiceBuilder::new()
    .layer(LoadShedLayer::new())
    .service(my_service);
```

When `poll_ready` returns an error from the inner service (e.g., from
`ConcurrencyLimit`), `LoadShed` converts the error into `Err(Overloaded)` and
*does not call the inner service*. This is "fail fast" under load—better to
reject immediately than queue indefinitely.

## Buffer

```rust
use tower::buffer::BufferLayer;

let svc = ServiceBuilder::new()
    .layer(BufferLayer::new(32))
    .service(my_non_clone_service);
```

`Buffer` spawns a background task that runs the inner service. It provides a
`Clone`-able handle that can be sent to multiple tasks. The buffer size limits
how many requests can be queued.

Use `Buffer` when:
- Your inner service is not `Clone` (e.g., it owns a connection).
- You need to share a single service across many tasks.
- You want to bound the request queue.

## Steer — routing between services

```rust
use tower::steer::Steer;

let svc = Steer::new(
    [svc_a, svc_b, svc_c],
    |req: &Request, _services: &[_]| {
        // Return the index of the service to use for this request
        if req.starts_with("A") { 0 }
        else if req.starts_with("B") { 1 }
        else { 2 }
    },
);
```

`Steer` routes requests to different services based on a routing function.
This is how Axum's `Router` works internally.

## Hedge — hedged requests

```rust
use tower::hedge::Hedge;

// Send a second request if the first doesn't complete within `latency_percentile`
// and within `hedge_delay`
let svc = Hedge::new(my_service, hedge_policy, latency_percentile, min_data_points);
```

Hedging is useful for tail latency reduction in distributed systems: if a
request is slow, send a second identical request and use whichever responds
first. Requires the inner service to handle duplicate requests safely.

## Utility services

### `MapRequest` / `MapResponse`

```rust
use tower::util::{MapRequest, MapResponse};

let svc = MapRequest::new(my_service, |req: String| req.to_uppercase());
let svc = MapResponse::new(my_service, |resp: String| format!("[{}]", resp));
```

### `Then` / `AndThen`

```rust
use tower::util::Then;

let svc = Then::new(my_service, |result: Result<Response, Error>| async move {
    match result {
        Ok(resp) => Ok(transform(resp)),
        Err(e) => Err(log_and_convert(e)),
    }
});
```

### `BoxService`

```rust
use tower::util::BoxService;

let svc: BoxService<Request, Response, Error> = BoxService::new(my_service);
```

Type-erased service. Use when you can't name the concrete type.

## Building a real stack

Here's a production service stack:

```rust
use tower::ServiceBuilder;
use tower::limit::{ConcurrencyLimitLayer, RateLimitLayer};
use tower::load_shed::LoadShedLayer;
use tower::timeout::TimeoutLayer;
use tower::retry::RetryLayer;
use tower::buffer::BufferLayer;
use std::time::Duration;

fn build_service<S>(inner: S) -> impl Service<Request, Response = S::Response, Error = BoxError>
where
    S: Service<Request> + Clone + Send + 'static,
    S::Response: Send + 'static,
    S::Error: Into<BoxError> + Send + 'static,
    S::Future: Send,
    Request: Clone + Send + 'static,
{
    ServiceBuilder::new()
        .buffer(64)                                          // 5. Clone-able handle
        .layer(LoadShedLayer::new())                         // 4. Fail fast under load
        .layer(ConcurrencyLimitLayer::new(100))              // 3. Max 100 in-flight
        .layer(TimeoutLayer::new(Duration::from_secs(5)))    // 2. 5s timeout
        .layer(RetryLayer::new(RetryOnError { max_attempts: 3 })) // 1. Retry on error
        .service(inner)
}
```

Stack order (from inside out):
1. **Retry**: catches errors and retries.
2. **Timeout**: each attempt (including retries) has a 5s timeout.
3. **Concurrency limit**: at most 100 concurrent requests.
4. **Load shed**: if concurrency limit rejects, fail fast.
5. **Buffer**: makes the whole stack `Clone`-able and queues requests.

## Exercise 16.1: Compose a stack

Take the 50%-failure service from Chapter 13. Compose a stack with:
1. Retry up to 3 times with exponential backoff.
2. 3-second timeout per attempt.
3. Concurrency limit of 5.
4. Logging of each attempt.
5. Test that ~99.9% of requests succeed (50% failure with 3 retries =
   `1 - 0.5^4 = 93.75%`, plus timeouts may cause more—adjust expectations).

## Exercise 16.2: Rate-limited API client

Build a service that calls an external API, rate-limited to 10 req/s:
1. Use `RateLimitLayer` or `RateLimit`.
2. Test by sending 20 concurrent requests and verifying they complete in ~2
   seconds (10/sec).
3. Verify that `poll_ready` blocks when budget is exhausted.

## Summary

- Tower provides production-grade middleware: timeout, retry, rate limit,
  concurrency limit, load shed, buffer, steer, hedge.
- Compose layers with `ServiceBuilder`—pay attention to ordering.
- `Buffer` makes non-`Clone` services `Clone` and bounds queue depth.
- `LoadShed` converts backpressure errors into immediate rejection.
- Always include timeout + concurrency limit in production stacks.

**Next: Chapter 17 —** Tower-HTTP: CORS, tracing, compression, authentication,
and serving static files—HTTP-specific middleware that works with any HTTP
service, not just Axum.
