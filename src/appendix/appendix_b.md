# Appendix B — Crate Map

The Tokio/Tower/Axum ecosystem is a constellation of crates. Here's what each
does and when you need it.

## Core runtime

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `tokio` | Async runtime: scheduler, I/O, timers, sync, signals | **Always** |
| `tokio-stream` | `Stream` trait, `StreamExt`, adapters, wrappers | When working with streams |
| `tokio-util` | Codec framework, `CancellationToken`, combinators | Production servers |
| `tokio-test` | Test utilities for Tokio (time mocking, etc.) | Testing |

## Tower stack

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `tower` | Core `Service` and `Layer` traits, middleware | When using or writing middleware |
| `tower-layer` | `Layer` trait (re-exported by `tower`) | Rarely directly |
| `tower-service` | `Service` trait (re-exported by `tower`) | Rarely directly |
| `tower-http` | HTTP-specific middleware (cors, trace, compression, etc.) | **Always** for web services |
| `tower-test` | Testing utilities for Tower services | Testing middleware |

## Axum stack

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `axum` | Web framework: routing, extractors, responses | **Always** for web |
| `axum-core` | Core traits re-exported by `axum` | Rarely directly |
| `axum-extra` | Additional extractors, typed headers, `RouterExt` | Optional extras |
| `axum-test` | Test helpers for Axum (may be built in) | Testing |

## HTTP layer

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `hyper` | HTTP/1.1 and HTTP/2 implementation | Indirectly (axum uses it) |
| `hyper-util` | Utilities for `hyper` (client, server helpers) | When using `hyper` directly |
| `http` | `Request`, `Response`, `Method`, `StatusCode`, `HeaderMap` | **Always** for web |
| `http-body` | `Body` trait | Indirectly |
| `http-body-util` | Body utilities (`Body::from_stream`, etc.) | Streaming responses |

## Bytes and serialization

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `bytes` | `Bytes`, `BytesMut` — zero-copy byte buffers | **Always** |
| `serde` | Serialization framework | **Always** for JSON |
| `serde_json` | JSON serialization/deserialization | JSON APIs |
| `serde_urlencoded` | `x-www-form-urlencoded` (used by `Form`) | Form handling |

## Async utilities

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `async-trait` | `async fn` in traits (until stable) | Trait-based abstractions |
| `async-stream` | `stream!` macro for custom streams | Complex stream logic |
| `futures` | `StreamExt`, combinators, `FutureExt` | Often (or use `tokio-stream`) |
| `pin-project` | Safe `Pin` projections for custom futures | Custom middleware/services |

## Observability

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `tracing` | Structured logging framework | **Always** |
| `tracing-subscriber` | Log output (fmt, JSON, env filter) | **Always** |
| `tracing-opentelemetry` | Export traces to OTEL collectors | Distributed tracing |
| `metrics` | Metrics facade | Custom metrics |
| `metrics-exporter-prometheus` | Prometheus metrics endpoint | Production monitoring |
| `console-subscriber` | `tokio-console` instrumentation | Debugging task stalls |

## Database and networking

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `sqlx` | Async SQL toolkit (Postgres, MySQL, SQLite) | Database apps |
| `deadpool` / `bb8` | Connection pooling | Database apps |
| `redis` | Redis client with async support | Caching, pub/sub |
| `reqwest` | HTTP client (built on `hyper` + `tokio`) | Calling other services |
| `tonic` | gRPC framework (built on Tower + Tokio) | gRPC services |
| `jsonwebtoken` | JWT creation and verification | Auth |
| `argon2` | Password hashing | Auth |

## Development and testing

| Crate | Purpose | Usually needed? |
|-------|---------|----------------|
| `anyhow` | Flexible error type with context | Application code |
| `thiserror` | Derive `Error` for enums | Library/app error types |
| `dotenvy` | Load `.env` files | Configuration |
| `clap` | CLI argument parsing | CLIs |
| `tokio-test` | Mock Tokio time, test runtime | Testing time-dependent code |

## Feature flags worth knowing

### `tokio`

```toml
# Production: only what you need
tokio = { version = "1", features = [
    "rt-multi-thread",
    "macros",
    "net",
    "time",
    "sync",
    "signal",
] }

# Avoid "full" in production - it includes fs, process, io-util, etc.
```

### `tower`

```toml
tower = { version = "0.5", features = [
    "timeout",
    "retry",
    "limit",
    "load-shed",
    "buffer",
    "util",
] }
```

### `tower-http`

```toml
tower-http = { version = "0.6", features = [
    "trace",
    "cors",
    "compression-gzip",
    "compression-br",
    "decompression-gzip",
    "limit",
] }
```

### `axum`

```toml
axum = { version = "0.8", features = [
    "macros",   # debug_handler!, debug_middleware!
    "ws",       # WebSocket support
] }
```

## Relationship diagram

```
       ┌─────────────────┐
       │    Your App      │
       ├─────────────────┤
       │      axum        │  Routing, extractors, handlers
       ├─────────────────┤
       │   tower-http     │  CORS, tracing, compression
       ├─────────────────┤
       │     tower        │  timeout, retry, concurrency_limit
       ├─────────────────┤
       │  hyper / http    │  HTTP protocol
       ├─────────────────┤
       │     tokio        │  Executor, I/O, timers, channels
       ├─────────────────┤
       │   mio / OS       │  epoll, kqueue, IOCP
       └─────────────────┘
```

Each layer depends on the one below it. You can use any layer directly —
Tower middleware works without Axum, Tokio works without Tower, and so on.
