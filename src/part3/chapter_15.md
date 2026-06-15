# Chapter 15 — The `Layer` Trait

In Chapter 14 we composed middleware by wrapping services directly:

```rust
let service = TimeoutService::new(LogService::new(SqrtService::new(...), ...), ...);
```

This works but has two problems:
1. **Type explosion.** The type of `service` is
   `TimeoutService<LogService<SqrtService>>`, and it gets worse with each
   layer.
2. **No separation of construction and application.** You can't pass around
   "the idea of adding a timeout" without already having a service to wrap.

The `Layer` trait solves both.

## The `Layer` trait

```rust
pub trait Layer<S> {
    type Service;

    fn layer(&self, service: S) -> Self::Service;
}
```

A `Layer` takes a service and returns a new (wrapped) service. It separates
**construction** (the layer holds configuration) from **application** (calling
`.layer(inner)` actually builds the wrapped service).

### A `TimeoutLayer`

```rust
use std::time::Duration;
use tower::Layer;

#[derive(Clone)]
struct TimeoutLayer {
    duration: Duration,
}

impl TimeoutLayer {
    fn new(duration: Duration) -> Self {
        TimeoutLayer { duration }
    }
}

impl<S> Layer<S> for TimeoutLayer {
    type Service = TimeoutService<S>;

    fn layer(&self, service: S) -> TimeoutService<S> {
        TimeoutService::new(service, self.duration)
    }
}
```

Now you can create a layer once and apply it to many services:

```rust
let timeout = TimeoutLayer::new(Duration::from_secs(5));

let service1 = timeout.layer(sqrt_service);
let service2 = timeout.layer(another_service);
```

## `ServiceBuilder` — compose layers

`tower::ServiceBuilder` composes multiple layers into a single pipeline:

```rust
use tower::ServiceBuilder;

let service = ServiceBuilder::new()
    .layer(TimeoutLayer::new(Duration::from_secs(5)))
    .layer(ConcurrencyLimitLayer::new(100))
    .layer(LogLayer::new("my-service"))
    .service(SqrtService::new("http://localhost:8080".into()));
```

The resulting type is opaque—you don't need to name it. Use `impl Service` in
return types.

### Stack order

Layers are applied **bottom to top** in `ServiceBuilder` but wrap from
**outside in**:

```rust
ServiceBuilder::new()
    .layer(A)  // outermost—wraps everything below
    .layer(B)  // middle
    .layer(C)  // innermost—closest to the actual service
    .service(svc)
```

Requests flow: `A → B → C → svc`. Responses flow: `svc → C → B → A`.

> **Mnemonic:** The first `.layer()` is the **last** to touch the request
> before it reaches the inner service. Timeout goes on the inside (closest to
> the service), logging goes on the outside.

### Real example with `tower` built-ins

```rust
use tower::{ServiceBuilder, limit::ConcurrencyLimitLayer, timeout::TimeoutLayer};
use tower_http::trace::TraceLayer;
use std::time::Duration;

let service = ServiceBuilder::new()
    .layer(TraceLayer::new_for_http())  // outermost: log all HTTP traffic
    .layer(ConcurrencyLimitLayer::new(100))  // limit in-flight requests
    .layer(TimeoutLayer::new(Duration::from_secs(5)))  // innermost: timeout each request
    .service(my_service);
```

Here:
1. `TraceLayer` logs the request as it enters and the response as it leaves
   (wrapping everything).
2. `ConcurrencyLimitLayer` rejects requests if 100 are already in-flight.
3. `TimeoutLayer` cancels the actual service call after 5 seconds.

## Writing a `Layer` from scratch: `LogLayer`

Let's write a complete Layer implementation:

```rust
use std::marker::PhantomData;
use tower::{Layer, Service};

#[derive(Clone)]
struct LogLayer {
    name: &'static str,
}

impl LogLayer {
    fn new(name: &'static str) -> Self {
        LogLayer { name }
    }
}

impl<S> Layer<S> for LogLayer {
    type Service = LogService<S>;

    fn layer(&self, service: S) -> LogService<S> {
        LogService::new(service, self.name)
    }
}
```

## `Layer` vs `Fn`

Sometimes you see layers created with closures:

```rust
ServiceBuilder::new()
    .layer_fn(|inner| TimeoutService::new(inner, Duration::from_secs(5)))
    .service(my_service);
```

`layer_fn` takes a closure `Fn(S) -> T` and creates a `Layer` from it.
Convenient for one-off middleware where you don't want to define a named
`Layer` type.

But for reusable middleware, defining a proper `Layer` type is better:
- It's `Clone` (closures may not be).
- It's named (can be stored in structs).
- It can implement other traits (`Debug`, config serialization).

## `ServiceBuilder` advanced features

### `buffer` — make a service `Clone`

Some services are not `Clone` (they own connection state). `Buffer` wraps them
with a channel and a spawned task, making them `Clone + Send`:

```rust
use tower::buffer::BufferLayer;

let service = ServiceBuilder::new()
    .buffer(32)  // buffer up to 32 requests
    .service(non_clone_service);
```

This spawns a background task that processes requests sequentially. The
`Buffer` wrapper can be cloned and sent to multiple tasks.

### `map_request` / `map_response`

Transform the request before passing it down, or the response before returning
it:

```rust
ServiceBuilder::new()
    .map_request(|req: String| req.to_uppercase())
    .service(echo_service);
```

Now all requests are uppercased before reaching `echo_service`.

### `map_err`

Transform errors:

```rust
ServiceBuilder::new()
    .map_err(|e: MyError| format!("error: {}", e))
    .service(my_service);
```

### `then` / `and_then`

Apply async transformations:

```rust
ServiceBuilder::new()
    .then(|response: Result<Response, Error>| async move {
        match response {
            Ok(resp) => Ok(resp),  // could modify resp
            Err(e) => Err(e),
        }
    })
    .service(my_service);
```

## `BoxService` — type erasure

When you can't name the type (dynamically constructed stacks, conditional
layers), use `BoxService`:

```rust
use tower::util::BoxService;

let service: BoxService<Request, Response, Error> = if enable_timeout {
    BoxService::new(TimeoutService::new(svc, Duration::from_secs(5)))
} else {
    BoxService::new(svc)
};
```

`BoxService` uses `Box<dyn Future>` internally, so there's an allocation cost.
Use sparingly—prefer `impl Service` in return types.

## Exercise 15.1: `ConfigLayer`

Write a `Layer` that injects configuration into a service:

```rust
struct ConfigLayer {
    config: AppConfig,
}

// The wrapped service's call() gets access to config via a request extension
```

Hint: Use `http::Extensions` on the request to pass config data. You'll need
to understand request extensions, which we'll cover in Chapter 20.

## Exercise 15.2: Conditional layer

Using `ServiceBuilder` and `BoxService`, build a service stack that
conditionally includes a timeout layer based on a command-line flag. The
resulting service type should be `BoxService<Request, Response, Error>`.

## Summary

- `Layer` separates middleware construction (config) from application (wrapping
  a service).
- `ServiceBuilder` composes layers: first `.layer()` = outermost wrapper.
- `layer_fn` for quick one-off layers; proper `Layer` types for reusability.
- `Buffer` makes non-`Clone` services `Clone`.
- `BoxService` for type-erased services (with allocation cost).

**Next: Chapter 16 —** A tour of Tower's built-in middleware: timeout, retry,
rate limiting, concurrency limit, buffer, and load shedding.
