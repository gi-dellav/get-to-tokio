# Chapter 24 — Middleware in Axum

Axum *is* Tower. Every middleware you learned in Chapters 13–17 works here.
But Axum also provides ergonomic shortcuts for the most common cases.

## Applying middleware: `layer` and `route_layer`

```rust
use axum::{Router, middleware};
use tower_http::trace::TraceLayer;

let app = Router::new()
    .route("/", get(home))
    // layer() applies middleware to ALL routes in this router
    .layer(TraceLayer::new_for_http());

// route_layer() applies middleware to a SINGLE route
let app = Router::new()
    .route("/", get(home))
    .route("/admin", get(admin)
        .route_layer(middleware::from_fn(require_auth)));
```

- **`.layer(layer)`** — Applies the layer to all routes in the router and all
  nested routers below it.
- **`.route_layer(layer)`** — Applies the layer to only the routes declared
  *above* it in the current router.
- **`layer` on a method chain** — `get(handler).layer(layer)` applies the
  layer only to that specific route.

### Ordering rules

```rust
Router::new()
    .route("/a", get(a))
    .layer(layer1)          // layer1 applies to /a, /b, and everything nested
    .route("/b", get(b))
    .route_layer(layer2)    // layer2 applies to /a and /b (routes defined before it)
    .route("/c", get(c))    // layer2 does NOT apply to /c
    .nest("/api", api)      // layer2 does NOT apply to /api
    .layer(layer3);         // layer3 applies to EVERYTHING (outermost)
```

Request flow: `layer3 → layer1 → layer2 → handler`.

## `middleware::from_fn` — the simplest custom middleware

```rust
use axum::{
    middleware,
    response::Response,
    http::Request,
    body::Body,
};

async fn my_middleware(request: Request<Body>, next: middleware::Next) -> Response {
    // Pre-processing
    println!("Request: {} {}", request.method(), request.uri());

    let response = next.run(request).await;

    // Post-processing
    println!("Response: {}", response.status());

    response
}

let app = Router::new()
    .route("/", get(home))
    .layer(middleware::from_fn(my_middleware));
```

`middleware::from_fn` converts an `async fn(Request, Next) -> Response` into a
`Layer`. No `Service` impl needed.

### `from_fn_with_state`

If your middleware needs application state:

```rust
async fn auth_middleware(
    State(state): State<AppState>,
    request: Request<Body>,
    next: middleware::Next,
) -> Response {
    // use state
    next.run(request).await
}

let app = Router::new()
    .route("/", get(home))
    .layer(middleware::from_fn_with_state(state.clone(), auth_middleware));
```

### The `Next` type

`Next` wraps the remaining middleware stack. Call `next.run(request).await` to
send the request to the next layer. You get back a `Response`.

You can also decompose `Next`:

```rust
let (parts, body) = request.into_parts();
let new_request = Request::from_parts(parts, body);
```

### Error handling in middleware

Since `from_fn` returns `Response` (not `Result<Response, Error>`), errors must
be handled inside the middleware:

```rust
async fn error_middleware(request: Request<Body>, next: Next) -> Response {
    match do_something(&request) {
        Ok(_) => next.run(request).await,
        Err(e) => {
            tracing::error!("Middleware error: {}", e);
            (StatusCode::INTERNAL_SERVER_ERROR, "Internal error").into_response()
        }
    }
}
```

## `map_request` and `map_response`

For simple transforms, these are lighter than `from_fn`:

```rust
use axum::middleware;

// Modify the request before it reaches the handler
let app = Router::new()
    .route("/", get(home))
    .layer(middleware::map_request(|mut req: Request| {
        req.headers_mut().insert("x-custom", "value".parse().unwrap());
        req
    }));

// Modify the response after the handler
let app = Router::new()
    .route("/", get(home))
    .layer(middleware::map_response(|resp: Response| {
        let (mut parts, body) = resp.into_parts();
        parts.headers.insert("x-custom", "value".parse().unwrap());
        Response::from_parts(parts, body)
    }));
```

## Tower middleware in Axum

Any Tower `Layer` works directly:

```rust
use tower::ServiceBuilder;
use tower::timeout::TimeoutLayer;
use std::time::Duration;

let app = Router::new()
    .route("/", get(home))
    .layer(TimeoutLayer::new(Duration::from_secs(5)));
```

All the `tower-http` layers from Chapter 17 work the same way.

## Middleware ordering in practice

Here's a complete middleware stack for a production API:

```rust
use axum::{Router, middleware};
use tower::ServiceBuilder;
use tower_http::{
    trace::TraceLayer,
    cors::CorsLayer,
    compression::CompressionLayer,
    decompression::RequestDecompressionLayer,
    limit::RequestBodyLimitLayer,
};
use tower::timeout::TimeoutLayer;
use tower::limit::ConcurrencyLimitLayer;
use std::time::Duration;

fn build_app(state: AppState) -> Router {
    Router::new()
        .route("/api/users", get(list_users).post(create_user))
        .route("/api/users/{id}", get(get_user))
        .route("/health", get(health))
        // Route-specific: auth only on /api routes
        .route_layer(middleware::from_fn_with_state(state.clone(), auth))
        // Router-wide: timeout, concurrency, etc.
        .layer(TimeoutLayer::new(Duration::from_secs(30)))
        .layer(ConcurrencyLimitLayer::new(100))
        .layer(RequestBodyLimitLayer::new(10 * 1024 * 1024))
        .layer(RequestDecompressionLayer::new())
        .layer(CompressionLayer::new())
        .layer(CorsLayer::permissive())
        .layer(TraceLayer::new_for_http())
        .with_state(state)
}
```

Order (from handler outward):
1. Auth middleware (protects `/api` routes)
2. Timeout (30s per request)
3. Concurrency limit (100 in-flight)
4. Request body limit (10 MiB)
5. Request decompression
6. Response compression
7. CORS
8. Tracing/logging

## `middleware::from_extractor`

Inject custom extractors as middleware:

```rust
use axum::middleware::from_extractor;

// This middleware extracts the user before the handler
async fn extract_user() -> impl IntoResponse {
    // ...
}
```

> This is an advanced feature. Most auth patterns use `FromRequestParts`
> instead (custom extractors—Chapter 20).

## Exercise 24.1: Request timing middleware

Write middleware that:
1. Records the start time before the request.
2. Records the end time after the response.
3. Adds an `X-Request-Duration-ms` header to the response.
4. Logs requests that take longer than 1 second.

Use `middleware::from_fn`.

## Exercise 24.2: Rate-limiting middleware

Write a per-IP rate-limiting middleware:
1. Track requests per IP using `Arc<Mutex<HashMap<IpAddr, TokenBucket>>>`.
2. Each IP gets 10 requests per second.
3. If rate-limited, return `429 Too Many Requests` with a `Retry-After` header.
4. Apply it with `middleware::from_fn_with_state`.

## Summary

- `.layer()` on the router applies to all routes; `.route_layer()` applies
  above.
- `middleware::from_fn` is the simplest way to write custom middleware.
- `from_fn_with_state` for stateful middleware.
- Tower and `tower-http` layers compose naturally with Axum.
- Middleware ordering matters: auth first, then timeouts, then compression,
  then tracing outermost.

**Next: Chapter 25 —** Testing Axum applications: `oneshot`, test helpers, and
integration testing patterns.
