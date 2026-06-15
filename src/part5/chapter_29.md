# Chapter 29 — Production Checklist

You know how to build async Rust applications. Before you ship, here's the
checklist to make sure your service stays up, stays fast, and doesn't leak
memory at 3 AM.

## 1. Graceful shutdown

Everything we talked about in Chapters 5 and 12 comes together:

```rust
use tokio_util::sync::CancellationToken;
use tokio::signal;

#[tokio::main]
async fn main() {
    let token = CancellationToken::new();

    // Propagate shutdown to all components
    let app = build_router(token.clone());

    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();

    // Ctrl+C handler
    let shutdown_token = token.clone();
    tokio::spawn(async move {
        signal::ctrl_c().await.ok();
        tracing::info!("Shutdown signal received");
        shutdown_token.cancel();
    });

    axum::serve(listener, app)
        .with_graceful_shutdown(async move {
            token.cancelled().await;
        })
        .await
        .unwrap();

    tracing::info!("Server shut down cleanly");
}
```

**Checklist:**
- [ ] Each component receives a `CancellationToken` (or clone).
- [ ] Long-running tasks use `tokio::select! { _ = token.cancelled() => return }`.
- [ ] Drain timeout: give in-flight requests time to complete (e.g., 5 seconds).
- [ ] Log shutdown lifecycle (signal received → draining → done).

## 2. Timeouts everywhere

Every I/O operation should have a deadline:

- **Request timeout:** `TimeoutLayer` (Tower) — 30s for user-facing, 5s for
  internal services.
- **Connect timeout:** Set on the HTTP client.
- **Idle timeout:** `tower::timeout::TimeoutLayer` catches slow clients.
- **Keep-alive timeout:** Configure on the server (`hyper` settings).

```rust
use tower::timeout::TimeoutLayer;
use std::time::Duration;

let app = Router::new()
    .layer(TimeoutLayer::new(Duration::from_secs(30)));
```

**Checklist:**
- [ ] All HTTP handlers have a timeout layer.
- [ ] Database queries use `tokio::time::timeout`.
- [ ] External API calls use `tokio::time::timeout`.
- [ ] GRPC / streaming calls have idle timeouts.

## 3. Backpressure and limits

```rust
use tower::limit::ConcurrencyLimitLayer;
use tower_http::limit::RequestBodyLimitLayer;

let app = Router::new()
    .layer(ConcurrencyLimitLayer::new(100))
    .layer(RequestBodyLimitLayer::new(10 * 1024 * 1024));  // 10 MiB
```

**Checklist:**
- [ ] Concurrency limit on every service (prevents unbounded queuing).
- [ ] Request body size limit (prevents memory exhaustion).
- [ ] All channels are **bounded** (`mpsc::channel(N)`, never `unbounded_channel`).
- [ ] Connection pool sizes have maximums.
- [ ] `BufferLayer` has a reasonable bound.

## 4. Memory management

- **Use `Bytes` / `BytesMut`** instead of `Vec<u8>` for shared buffers.
  `Bytes::slice()` is zero-copy.
- **Avoid unbounded collections.** Use bounded channels, capped LRU caches,
  ring buffers.
- **Watch for accidental `.clone()` on large data.**
- **Be careful with `String::clone()` in hot paths.**
- **Use `Cow<str>` for strings that are usually static but occasionally
  dynamic.**

**Checklist:**
- [ ] Response/request bodies use `Bytes` where possible.
- [ ] Caches have eviction policies and size limits.
- [ ] No unbounded `Vec::push` based on user input.
- [ ] Memory profiling done under load.

## 5. Structured logging

```rust
use tower_http::trace::{TraceLayer, DefaultMakeSpan, DefaultOnResponse};
use tracing::Level;
use tracing_subscriber::{fmt, EnvFilter};

// Initialize
tracing_subscriber::fmt()
    .with_env_filter(EnvFilter::from_default_env())
    .json()  // structured JSON for log aggregation
    .init();

// Middleware
TraceLayer::new_for_http()
    .make_span_with(DefaultMakeSpan::new().level(Level::INFO))
    .on_response(
        DefaultOnResponse::new()
            .level(Level::INFO)
            .include_headers(true),
    );
```

**Checklist:**
- [ ] Structured logging (JSON) for production.
- [ ] Each request gets a unique `request_id`.
- [ ] Log levels controllable via environment variable (`RUST_LOG`).
- [ ] Sensitive data (passwords, tokens) are **redacted** from logs.
- [ ] Log sampling for high-throughput services.

## 6. Metrics and observability

```rust
use metrics::{counter, gauge, histogram};
use std::time::Instant;

async fn handle_with_metrics(req: Request) -> Response {
    let start = Instant::now();
    counter!("http.requests.total", 1, "method" => req.method().to_string());

    let response = handle(req).await;

    let duration = start.elapsed();
    histogram!("http.requests.duration", duration.as_secs_f64(),
        "method" => req.method().to_string(),
        "status" => response.status().as_u16().to_string(),
    );

    response
}
```

**Checklist:**
- [ ] Request count (by method, path, status).
- [ ] Request latency (p50, p95, p99).
- [ ] Error rate (by error type).
- [ ] In-flight request count (gauge).
- [ ] Database query latency and errors.
- [ ] Export metrics to Prometheus/OpenTelemetry.

## 7. Health checks

```rust
use axum::{Router, routing::get};

async fn health() -> &'static str {
    "OK"
}

async fn readiness() -> Result<&'static str, StatusCode> {
    if database_connected().await {
        Ok("Ready")
    } else {
        Err(StatusCode::SERVICE_UNAVAILABLE)
    }
}

let app = Router::new()
    .route("/healthz", get(health))       // liveness: is the process alive?
    .route("/readyz", get(readiness));     // readiness: can the process serve?
```

**Checklist:**
- [ ] `/healthz` — returns 200 if the process is alive (liveness probe).
- [ ] `/readyz` — returns 200 if the service can accept traffic (readiness
  probe). Checks DB, cache, dependencies.
- [ ] Kubernetes `livenessProbe` and `readinessProbe` configured.

## 8. Connection management

- **Use HTTP/2** for inter-service communication (multiplexing, header
  compression).
- **Set `keep-alive` timeouts** on the server.
- **Set `max_concurrent_streams`** for HTTP/2.
- **DNS caching:** `reqwest` caches DNS by default; `hyper` does not (use
  `hyper-util` with a resolver).

**Checklist:**
- [ ] Server has `SO_REUSEADDR` set (Tokio does this by default).
- [ ] Connection pool has max idle and max lifetime settings.
- [ ] DNS TTL is respected.

## 9. Security

- **Use HTTPS** (TLS) in production. Use `axum-server` with `rustls` or put
  nginx in front.
- **Validate all input:** path params, query params, headers, body.
- **Set secure headers:** `Content-Security-Policy`, `X-Content-Type-Options`,
  `X-Frame-Options`.
- **Limit request body size** (prevents OOM attacks).
- **CSRF protection** for cookie-based auth.
- **CORS:** be restrictive, not permissive.
- **Secrets:** environment variables, never in source. Use `dotenvy` for dev,
  a secret manager for production (Vault, AWS Secrets Manager).

**Checklist:**
- [ ] TLS enabled (HTTPS).
- [ ] Input validation on every endpoint.
- [ ] Request body size limit.
- [ ] CORS restricted to known origins.
- [ ] Secrets not in source code or config files.
- [ ] Dependency audit: `cargo audit` in CI.

## 10. Cargo features: slim your Tokio

```toml
[dependencies]
tokio = { version = "1", features = ["rt-multi-thread", "macros", "net", "time", "sync", "signal"] }
```

Don't use `features = ["full"]` in production. It pulls in `fs`, `process`,
`io-util`, and other features you might not need, increasing compile times and
binary size.

**Checklist:**
- [ ] Only enable the Tokio features you actually use.
- [ ] Use `cargo tree --edges features` to audit dependency features.
- [ ] Run `cargo audit` and `cargo deny` in CI.

## 11. Panic handling

```rust
// Don't let panics take down the whole server
std::panic::set_hook(Box::new(|info| {
    tracing::error!("Panic: {}", info);
}));

// Wrap handlers to catch panics (axum does this automatically via tower)
```

**Checklist:**
- [ ] Panic hook sends panics to logs/metrics.
- [ ] `JoinSet` tasks handle `JoinError` (panics in spawned tasks).
- [ ] No `unwrap()` in production code paths (use `?`, `.expect()` only for
  invariants).

## 12. Testing before deployment

- **Unit tests:** Extractors, middleware, business logic.
- **Integration tests:** Full `Router` with `oneshot`.
- **Load tests:** `wrk`, `oha`, `k6` against a running instance.
- **Soak tests:** Run under load for hours to check for memory leaks.
- **Chaos tests:** Kill backends, check retry and circuit breaker behavior.

**Checklist:**
- [ ] CI runs `cargo test` and `cargo clippy`.
- [ ] Load test at 2x expected peak traffic before deploy.
- [ ] Memory profile under sustained load (check for leaks).
- [ ] Graceful shutdown tested under load.

## 13. `tokio-console` for debugging

```toml
[dependencies]
console-subscriber = "0.4"

# Run with:
# RUSTFLAGS="--cfg tokio_unstable" cargo run --features tokio/tracing
# Then: tokio-console
```

`tokio-console` shows:
- Active tasks and their states.
- Waker counts (high = busy).
- Poll durations (long = blocking async task).
- Resource usage.

**Checklist:**
- [ ] Run `tokio-console` in staging to verify task count is stable.
- [ ] Check for tasks that never complete (leaks).
- [ ] Verify no task runs for > 1ms without yielding.

## Summary

Production readiness is about **limits, timeouts, backpressure, and
observability.** Every unbounded resource—queues, connections, memory—is a
future outage. Every missing timeout is a future hang. Every unlogged error is
a future debugging session at 3 AM.

The patterns in this book—Tower middleware for concurrency and timeouts,
structured logging with `tracing`, graceful shutdown with `CancellationToken`,
and channels with bounds—give you the tools. The checklist above tells you
where to apply them.

**You've reached the end of the book.** Flip to the Appendices for quick
reference: the async Rust cheat sheet, the crate map, and further reading.

**Happy building! 🦀**
