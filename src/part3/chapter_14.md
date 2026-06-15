# Chapter 14 — Middleware as Nested Services

Middleware is the "middle" layer that sits between the caller and the actual
service. In Tower, middleware *is* a service that wraps another service. The
onion model:

```
Request → [Timeout → [Retry → [Logging → [ActualService]]]] → Response
```

Each layer is itself a `Service<Request>`. The outermost service's `call`
delegates to the inner service's `call`, possibly transforming the request,
response, or error.

## The pattern

Every Tower middleware follows this structure:

1. **Wrapper struct** — holds the inner service and any config.
2. **`Service` impl** — `poll_ready` delegates to inner; `call` wraps inner's
   `call` with extra logic.
3. **Custom `Future`** — the return type of `call`, which wraps the inner
   future and applies the middleware logic.

## Example: `LogService`

Let's build a service that logs every request and response:

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};
use tower::Service;

#[derive(Clone)]
struct LogService<S> {
    inner: S,
    service_name: &'static str,
}

impl<S> LogService<S> {
    fn new(inner: S, service_name: &'static str) -> Self {
        LogService { inner, service_name }
    }
}

// The custom future
struct LogFuture<F> {
    inner: F,
    service_name: &'static str,
}

impl<F, Response, Error> Future for LogFuture<F>
where
    F: Future<Output = Result<Response, Error>>,
{
    type Output = Result<Response, Error>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        // Safety: we never move the fields
        let this = unsafe { self.get_unchecked_mut() };
        let result = unsafe { Pin::new_unchecked(&mut this.inner) }.poll(cx);

        if let Poll::Ready(ref r) = result {
            match r {
                Ok(_) => println!("[{}] Request succeeded", this.service_name),
                Err(_) => println!("[{}] Request failed", this.service_name),
            }
        }

        result
    }
}

impl<S, Request> Service<Request> for LogService<S>
where
    S: Service<Request>,
{
    type Response = S::Response;
    type Error = S::Error;
    type Future = LogFuture<S::Future>;

    fn poll_ready(&self, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        self.inner.poll_ready(cx)
    }

    fn call(&self, req: Request) -> Self::Future {
        println!("[{}] Received request", self.service_name);
        LogFuture {
            inner: self.inner.call(req),
            service_name: self.service_name,
        }
    }
}
```

There's a lot of `unsafe` here because we're hand-rolling `Pin` projections.
This is tedious and error-prone. Enter `pin-project`.

## Using `pin-project` for safe projections

```rust
use pin_project::pin_project;

#[pin_project]
struct LogFuture<F> {
    #[pin]
    inner: F,
    service_name: &'static str,
}

impl<F, Response, Error> Future for LogFuture<F>
where
    F: Future<Output = Result<Response, Error>>,
{
    type Output = Result<Response, Error>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.project();
        let result = this.inner.poll(cx);

        if let Poll::Ready(ref r) = result {
            match r {
                Ok(_) => println!("[{}] Request succeeded", this.service_name),
                Err(_) => println!("[{}] Request failed", this.service_name),
            }
        }

        result
    }
}
```

`self.project()` splits the `Pin<&mut Self>` into:
- `this.inner`: `Pin<&mut F>` (because of `#[pin]`)
- `this.service_name`: `&mut &'static str` (not pinned)

No more `unsafe`! This is the idiomatic way to write Tower middleware futures.

## Example: `TimeoutService`

A timeout service that cancels the inner request if it takes too long:

```rust
use pin_project::pin_project;
use tokio::time::{timeout, Duration, Timeout};

#[derive(Clone)]
struct TimeoutService<S> {
    inner: S,
    duration: Duration,
}

#[pin_project]
struct TimeoutFuture<F> {
    #[pin]
    inner: Timeout<F>,
}

impl<S, Request> Service<Request> for TimeoutService<S>
where
    S: Service<Request>,
    S::Error: Into<BoxError>,
{
    type Response = S::Response;
    type Error = BoxError;
    type Future = TimeoutFuture<S::Future>;

    fn poll_ready(&self, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        self.inner.poll_ready(cx).map_err(Into::into)
    }

    fn call(&self, req: Request) -> Self::Future {
        TimeoutFuture {
            inner: timeout(self.duration, self.inner.call(req)),
        }
    }
}

impl<F, T, E> Future for TimeoutFuture<F>
where
    F: Future<Output = Result<T, E>>,
    E: Into<BoxError>,
{
    type Output = Result<T, BoxError>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        match self.project().inner.poll(cx) {
            Poll::Ready(Ok(Ok(result))) => Poll::Ready(Ok(result)),
            Poll::Ready(Ok(Err(e))) => Poll::Ready(Err(e.into())),
            Poll::Ready(Err(_elapsed)) => {
                Poll::Ready(Err("request timed out".into()))
            }
            Poll::Pending => Poll::Pending,
        }
    }
}
```

Now we can wrap any service with a timeout:

```rust
let service = TimeoutService::new(my_service, Duration::from_secs(5));
let result = service.oneshot(request).await?;
```

## The onion model visualized

```
poll_ready:  outer → inner → inner-inner → leaf
call:        outer wraps inner wraps inner-inner wraps leaf
```

Each layer:
1. `poll_ready`: usually delegates to inner (but could add its own checks).
2. `call`: wraps the inner call with pre/post-processing.

## Composition by hand

```rust
let service = SqrtService::new("http://localhost:8080".into());
let service = LogService::new(service, "sqrt");
let service = TimeoutService::new(service, Duration::from_secs(5));
let service = ConcurrencyLimitService::new(service, 100);

let result = service.oneshot(2.0).await?;
```

Each wrapping creates a new `Service` type. The types nest, which is fine
until you need to name them (in return types, struct fields, etc.). That's
where `ServiceBuilder` and `Layer` come in—Chapter 15.

## Exercise 14.1: RetryService

Implement a `RetryService` that:
1. Wraps an inner service.
2. If the inner returns `Err`, retries up to `max_retries` times.
3. Uses exponential backoff between retries.
4. Implement the custom future with `pin_project`.
5. Test it with the 50%-failure service from Chapter 13.

## Exercise 14.2: Metrics middleware

Implement a service that:
1. Tracks the number of in-flight requests.
2. Tracks total requests (succeeded vs failed).
3. Tracks latency (histogram of `call` duration).
4. Exposes metrics via a separate `GET /metrics` endpoint (for now, just print
   them).
5. Use `Arc<AtomicU64>` for counters.

## Summary

- Middleware = a `Service` that wraps another `Service`.
- `poll_ready` usually delegates to the inner service.
- `call` wraps the inner future with pre/post logic.
- Use `pin_project` for safe `Pin` projections on custom futures.
- Composition by hand works but produces deeply nested types.

**Next: Chapter 15 —** Layers: separating construction from behavior so you can
compose middleware without nested generics.
