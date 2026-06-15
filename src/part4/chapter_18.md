# Chapter 18 — Hello Axum

After 17 chapters of fundamentals, we finally get to the web framework. And
because you understand Tokio and Tower, Axum will feel like a natural
progression, not magic.

## What is Axum?

Axum is a web framework built on Tower and Tokio. Its design philosophy:

1. **Type-safe routing** — The compiler catches missing extractors, wrong
   response types, and state mismatches at compile time.
2. **Tower-native** — Axum's `Router` is a `Service`. Every Tower middleware
   works with Axum. Every Axum handler can be wrapped in a Tower layer.
3. **No macros** — Routes are built with the builder pattern. No `#[get("/")]`
   or DSL. Just Rust functions.
4. **Zero-cost abstractions** — Extractors, responses, and routing overhead
   compile away. There's no reflection, no allocation unless you ask for it.

## Your first Axum app

```rust
use axum::{Router, routing::get};
use tokio::net::TcpListener;

#[tokio::main]
async fn main() {
    let app = Router::new()
        .route("/", get(hello_world));

    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();
    println!("Listening on http://127.0.0.1:3000");

    axum::serve(listener, app).await.unwrap();
}

async fn hello_world() -> &'static str {
    "Hello, world!"
}
```

Let's unpack this:

1. **`Router::new()`** creates a new router—an empty routing table.
2. **`.route("/", get(hello_world))`** registers a handler for `GET /`. The
   handler is just an async function.
3. **`axum::serve(listener, app)`** binds the router to the TCP listener and
   starts serving. It runs until the listener is closed or a shutdown signal
   triggers.

The handler `hello_world` returns `&'static str`. This is valid because
`&'static str` implements `IntoResponse`—anything that can be an HTTP response
body.

## Handlers

A handler is an `async fn` whose arguments implement `FromRequest` and whose
return type implements `IntoResponse`:

```rust
async fn handler(
    // Arguments: extractors (implement FromRequest)
    method: Method,
    uri: Uri,
    headers: HeaderMap,
    body: String,
) -> impl IntoResponse {
    // Body: implements IntoResponse
    format!("Method: {method}, URI: {uri}, Headers: {headers:?}, Body: {body}")
}
```

Handlers can take up to 16 extractor arguments (more on configuration). The
order doesn't matter. Types are inferred.

## Multiple routes

```rust
let app = Router::new()
    .route("/", get(home))
    .route("/users", get(list_users).post(create_user))
    .route("/users/{id}", get(get_user).put(update_user).delete(delete_user))
    .route("/health", get(health_check));
```

- `get`, `post`, `put`, `delete`, `patch`, `head`, `options`, `trace`: method
  filters.
- `any`: matches any method.
- Path segments can be static (`/users`) or parameterized (`/users/{id}`).

## `axum::serve` — what it does

```rust
axum::serve(listener, app).await
```

This:
1. Wraps your `Router` in a Tokio task.
2. Accepts connections from the listener.
3. For each connection, runs HTTP/1.1 or HTTP/2 (via `hyper`).
4. Routes each request to the matching handler.
5. Returns the response.

Under the hood, `axum::serve` uses `hyper::server::conn::http1` and
`hyper::server::conn::http2`.

### Graceful shutdown

```rust
use tokio_util::sync::CancellationToken;

let token = CancellationToken::new();
let app = Router::new().route("/", get(handler));

axum::serve(listener, app)
    .with_graceful_shutdown(async move {
        token.cancelled().await;
        println!("Shutting down gracefully...");
    })
    .await
    .unwrap();
```

The `with_graceful_shutdown` method takes a future. When that future completes:
1. The server stops accepting new connections.
2. Existing connections can drain (HTTP/1.1 `Connection: close` is sent).
3. The server exits.

## The router IS a `Service`

This is the most important architectural insight:

```rust
use tower::Service;

// Router<()> implements Service<Request<Body>>
// So you can use any Tower middleware with it:
use tower::ServiceBuilder;
use tower_http::trace::TraceLayer;

let app = Router::new()
    .route("/", get(handler))
    .layer(TraceLayer::new_for_http());

// You can also call it manually:
let response = app.oneshot(request).await.unwrap();
```

Because `Router` is a `Service`, you can:
- Use it as a sub-service inside a larger Tower stack.
- Test it with `tower::ServiceExt::oneshot` (no HTTP server needed!).
- Nest routers inside each other (Chapter 19).

## `Router` state

The `Router<S>` is generic over its state type. `Router<()>` has no state.
Add state with `.with_state()`:

```rust
let app = Router::new()
    .route("/", get(handler))
    .with_state(my_shared_state);  // Router<AppState>
```

Handlers that need state use the `State` extractor:

```rust
async fn handler(State(state): State<AppState>) -> impl IntoResponse {
    // use state
}
```

We'll cover state in depth in Chapter 23.

## The server struct (from 0.8+)

Axum 0.8 simplified serving:

```rust
use axum::serve;
use tokio::net::TcpListener;

let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();
serve(listener, app).await.unwrap();
```

`serve` is a function that returns a future. Call `.await` on it and it runs
forever (or until shutdown). No more `Server::bind` builder.

## Exercise 18.1: First Axum server

Build an Axum server with three routes:
1. `GET /` — returns "Welcome!"
2. `GET /health` — returns "OK"
3. `GET /echo/{message}` — returns the message back

Test with `curl`.

## Exercise 18.2: Accept any method

Add a route that handles any HTTP method on `/any-method` using the `any`
method filter.

## Summary

- Axum builds on Tower: `Router` is a `Service`.
- Handlers are `async fn`s with extractor args and `IntoResponse` returns.
- `.route(path, get(handler))` registers routes.
- `axum::serve(listener, router).await` starts the server.
- `with_graceful_shutdown` for clean shutdown.
- Axum uses no macros—everything is typed and explicit.

**Next: Chapter 19 —** Routing in depth: path parameters, nested routers,
fallbacks, and how `Router` implements `Service`.
