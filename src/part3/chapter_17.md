# Chapter 17 — Tower-HTTP

`tower-http` is a collection of HTTP-specific Tower middleware. It works with
**any** HTTP service—Axum, `hyper`, `warp`, or your own custom server—because
it operates on `http::Request` and `http::Response` types.

> **The key insight:** `tower-http` middleware is not Axum-specific. If you
> learn these layers once, you can use them anywhere in the Tower ecosystem.

## `TraceLayer` — structured logging

The most important middleware for production observability:

```rust
use tower_http::trace::{TraceLayer, DefaultMakeSpan, DefaultOnRequest, DefaultOnResponse};
use tracing::Level;

let svc = ServiceBuilder::new()
    .layer(
        TraceLayer::new_for_http()
            .make_span_with(DefaultMakeSpan::new().level(Level::INFO))
            .on_request(DefaultOnRequest::new().level(Level::INFO))
            .on_response(DefaultOnResponse::new().level(Level::INFO))
    )
    .service(my_service);
```

This logs every request and response with method, URI, status code, and
latency—in structured form that tools like Grafana can ingest.

### Customizing trace output

```rust
use tower_http::trace::TraceLayer;
use tower_http::classify::{ServerErrorsFailureClass, SharedClassifier};

TraceLayer::new(
    SharedClassifier::new(ServerErrorsFailureClass::new(|status| {
        status.is_server_error()
    }))
)
```

This classifies responses: only server errors (5xx) are logged as errors; 4xx
are warnings; 2xx/3xx are info.

### Adding request/response bodies

```rust
TraceLayer::new_for_http()
    .on_request(|request: &Request<_>, _span: &Span| {
        tracing::info!("started {} {}", request.method(), request.uri().path());
    })
    .on_response(|response: &Response<_>, latency: Duration, _span: &Span| {
        tracing::info!("responded {} in {:?}", response.status(), latency);
    })
```

For production, be careful about logging request/response bodies—they can
contain sensitive data and be large.

## `CorsLayer` — Cross-Origin Resource Sharing

```rust
use tower_http::cors::{CorsLayer, Any};

let cors = CorsLayer::new()
    .allow_origin(Any)
    .allow_methods([Method::GET, Method::POST])
    .allow_headers([http::header::CONTENT_TYPE]);

let svc = ServiceBuilder::new()
    .layer(cors)
    .service(my_service);
```

### Restrictive CORS

```rust
let cors = CorsLayer::new()
    .allow_origin("https://example.com".parse::<HeaderValue>().unwrap())
    .allow_methods([Method::GET])
    .allow_headers([http::header::AUTHORIZATION])
    .max_age(Duration::from_secs(3600));
```

### Per-route CORS

You can apply different CORS policies to different routes. We'll see this in
Chapter 19 (Axum routing).

## `CompressionLayer` — response compression

```rust
use tower_http::compression::CompressionLayer;

let svc = ServiceBuilder::new()
    .layer(CompressionLayer::new())
    .service(my_service);
```

This compresses response bodies using gzip, brotli, or deflate, based on the
client's `Accept-Encoding` header. It compresses responses larger than a
threshold by default.

### Configuration

```rust
use tower_http::compression::{CompressionLayer, Predicate};

let compression = CompressionLayer::new()
    .gzip(true)
    .br(true)      // brotli
    .deflate(true)
    .compress_when(
        Predicate::SizeAbove(1024)  // only compress > 1 KiB
    );
```

## `DecompressionLayer` — request decompression

```rust
use tower_http::decompression::RequestDecompressionLayer;

let svc = ServiceBuilder::new()
    .layer(RequestDecompressionLayer::new())
    .service(my_service);
```

This decompresses request bodies that have `Content-Encoding: gzip` (etc.).
Works with gzip, brotli, deflate, and zstd.

## `Limit` — request body size limits

```rust
use tower_http::limit::RequestBodyLimitLayer;

let svc = ServiceBuilder::new()
    .layer(RequestBodyLimitLayer::new(4096))  // Max 4 KiB
    .service(my_service);
```

Requests exceeding the limit get a `413 Payload Too Large` response.

## `Auth` — authorization

```rust
use tower_http::auth::RequireAuthorizationLayer;

let svc = ServiceBuilder::new()
    .layer(RequireAuthorizationLayer::bearer("my-secret-token"))
    .service(my_service);
```

For more complex auth (JWT, OAuth), you'll typically write a custom extractor
in Axum (Chapter 27). But `RequireAuthorizationLayer` is useful for simple
service-to-service auth.

### Custom auth

```rust
use tower_http::auth::AsyncRequireAuthorizationLayer;

let svc = ServiceBuilder::new()
    .layer(AsyncRequireAuthorizationLayer::new(|req: Request<_>| async move {
        match req.headers().get("x-api-key") {
            Some(key) if key == "secret" => Ok(()),
            _ => Err(Response::builder().status(401).body("unauthorized".into()).unwrap()),
        }
    }))
    .service(my_service);
```

## `FollowRedirect` — client-side redirects

This is a **client-side** middleware (wraps a client service, like `reqwest`):

```rust
use tower_http::follow_redirect::FollowRedirectLayer;

let client = ServiceBuilder::new()
    .layer(FollowRedirectLayer::new())
    .service(http_client);
```

Automatically follows `301`, `302`, `303`, `307`, `308` redirects up to a
configurable limit.

## `ServeDir` / `ServeFile` — static files

These are **services**, not middleware (they produce responses, they don't wrap
another service):

```rust
use tower_http::services::{ServeDir, ServeFile};

// Serve files from ./static directory
let svc = ServeDir::new("static");

// Serve a single file
let svc = ServeFile::new("path/to/index.html");
```

`ServeDir` handles:
- Directory listings (optional)
- `index.html` for directory requests
- Range requests (`Range` header)
- `If-Modified-Since` / `ETag` caching
- Precompressed files (`.gz`, `.br`)

### Configuration

```rust
let svc = ServeDir::new("static")
    .precompressed_gzip()
    .precompressed_br()
    .fallback(ServeFile::new("static/404.html"));
```

## `SetRequestHeader` / `SetResponseHeader`

```rust
use tower_http::set_header::SetRequestHeaderLayer;

let svc = ServiceBuilder::new()
    .layer(SetRequestHeaderLayer::overriding(
        http::header::USER_AGENT,
        "my-app/1.0".parse().unwrap(),
    ))
    .service(client);
```

## `PropagateHeader` — pass headers through a proxy

```rust
use tower_http::propagate_headers::PropagateHeaderLayer;

let svc = ServiceBuilder::new()
    .layer(PropagateHeaderLayer::new(
        http::header::HeaderName::from_static("x-request-id"),
    ))
    .service(upstream_client);
```

Extracts `x-request-id` from the incoming request and injects it into the
outgoing request to the upstream. Essential for distributed tracing in a
microservice architecture.

## `AddExtension` — inject data into requests

```rust
use tower_http::add_extension::AddExtensionLayer;

let svc = ServiceBuilder::new()
    .layer(AddExtensionLayer::new(my_state))
    .service(my_service);
```

Injects a value into the request's `Extensions` map. Downstream services can
extract it. We'll use this pattern in Axum for shared state (though Axum has
its own `State` mechanism—see Chapter 23).

## Putting it together: a production Axum stack

```rust
use tower_http::{
    trace::TraceLayer,
    cors::CorsLayer,
    compression::CompressionLayer,
    decompression::RequestDecompressionLayer,
    limit::RequestBodyLimitLayer,
};

let middleware_stack = ServiceBuilder::new()
    .layer(TraceLayer::new_for_http())           // outermost: logging
    .layer(RequestBodyLimitLayer::new(10 * 1024 * 1024)) // 10 MiB limit
    .layer(RequestDecompressionLayer::new())      // decompress incoming
    .layer(CompressionLayer::new())               // compress outgoing
    .layer(CorsLayer::permissive());              // CORS (adjust for prod)
```

This stack, combined with Tower's timeout/concurrency-limit layers from Chapter
16, forms a battle-tested foundation for HTTP services.

## Exercise 17.1: Static file server

Build a static file server:
1. Use `ServeDir` to serve files from a `./public` directory.
2. Add `TraceLayer` for request logging.
3. Add `CompressionLayer` for gzip/brotli.
4. Add a `CorsLayer` that allows all origins (for dev).
5. Serve on port 8080. Test with a browser.

## Exercise 17.2: Request ID propagation

Build a simple proxy:
1. Accept HTTP requests.
2. Extract the `x-request-id` header (generate one if missing).
3. Forward the request to an upstream, adding the `x-request-id`.
4. Return the upstream's response with the `x-request-id` header added.
5. Use `PropagateHeaderLayer` + `SetResponseHeaderLayer`.

## Summary

- `tower-http` middleware works with any HTTP `Service`, not just Axum.
- `TraceLayer` provides structured request/response logging.
- `CorsLayer` handles CORS preflight and headers.
- `CompressionLayer`/`RequestDecompressionLayer` for transparent body
  compression.
- `RequestBodyLimitLayer` prevents memory exhaustion from large payloads.
- `ServeDir`/`ServeFile` serve static files with caching and range support.
- Compose HTTP middleware with Tower's concurrency/timeout layers for a
  complete stack.

**End of Part III.** You now understand the Tower `Service` abstraction,
middleware composition with `Layer`, and the rich ecosystem of Tower-HTTP. Time
to build web applications with Axum.

**Next: Chapter 18 —** Hello Axum: your first web server with routing,
handlers, and the ergonomic API that makes Rust web development a joy.
