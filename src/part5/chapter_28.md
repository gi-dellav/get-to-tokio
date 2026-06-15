# Chapter 28 — The Reverse Proxy

A reverse proxy sits between clients and backend servers, forwarding requests
and responses. It's a common pattern for load balancing, TLS termination, API
gateways, and routing. We'll build one with Axum and Tower.

## Architecture

```
Client → [Reverse Proxy :8080] → [Backend :3000]
                                    [Backend :3001]
                                    [Backend :3002]
```

Our proxy:
1. Receives HTTP requests on port 8080.
2. Forwards them to a backend (or backends).
3. Returns the backend's response to the client.
4. Supports WebSocket passthrough.

## Simple forwarding with `reqwest`

```rust
use axum::{
    Router, routing::any,
    response::Response,
    body::Body,
    http::{Request, Method},
};
use reqwest::Client;
use std::net::SocketAddr;

#[derive(Clone)]
struct ProxyState {
    client: Client,
    backend: SocketAddr,
}

async fn proxy_handler(
    State(state): State<ProxyState>,
    mut req: Request<Body>,
) -> Result<Response, AppError> {
    // Build the target URL
    let path = req.uri().path_and_query()
        .map(|pq| pq.as_str())
        .unwrap_or("/");
    let url = format!("http://{}{}", state.backend, path);

    // Read the request body
    let body_bytes = axum::body::to_bytes(req.into_body(), 10 * 1024 * 1024)
        .await
        .map_err(|_| AppError::BadRequest("Request body too large".into()))?;

    // Forward the request
    let response = state.client
        .request(req.method().clone(), &url)
        .headers(req.headers().clone())
        .body(body_bytes)
        .send()
        .await
        .map_err(|e| AppError::Internal(e.into()))?;

    // Convert the response back to axum types
    let mut builder = Response::builder()
        .status(response.status());

    for (key, value) in response.headers() {
        builder = builder.header(key, value);
    }

    let body = response
        .bytes()
        .await
        .map_err(|e| AppError::Internal(e.into()))?;

    Ok(builder
        .body(Body::from(body))
        .unwrap())
}

#[tokio::main]
async fn main() {
    let client = Client::builder()
        .pool_max_idle_per_host(10)
        .timeout(Duration::from_secs(30))
        .build()
        .unwrap();

    let state = ProxyState {
        client,
        backend: "127.0.0.1:3000".parse().unwrap(),
    };

    let app = Router::new()
        .route("/{*path}", any(proxy_handler))
        .with_state(state);

    let listener = TcpListener::bind("127.0.0.1:8080").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

This forwards every request to the backend. The `{*path}` wildcard captures
everything after the root.

## Streaming: avoid buffering the body

The approach above buffers the entire request and response bodies. For large
payloads or streaming responses, this is inefficient. Let's use streaming:

```rust
use hyper_util::rt::TokioIo;
use hyper_util::client::legacy::connect::HttpConnector;

async fn proxy_streaming(
    State(state): State<ProxyState>,
    req: Request<Body>,
) -> Result<Response<Body>, AppError> {
    let path = req.uri().path_and_query()
        .map(|pq| pq.as_str())
        .unwrap_or("/");
    let url = format!("http://{}{}", state.backend, path);

    // Use hyper client for streaming
    let (mut parts, body) = req.into_parts();
    parts.uri = url.parse().unwrap();

    let new_req = Request::from_parts(parts, body);

    // Forward using hyper client with streaming
    let resp = state.hyper_client
        .request(new_req)
        .await
        .map_err(|e| AppError::Internal(e.into()))?;

    let (parts, body) = resp.into_parts();
    // Convert hyper body to axum body
    let axum_body = Body::from_stream(body);

    Ok(Response::from_parts(parts, axum_body))
}
```

This streams both directions without buffering. The backend starts receiving
the request body as it arrives; the client starts receiving the response body
as the backend produces it.

## Load balancing

For multiple backends, use round-robin or random selection:

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

#[derive(Clone)]
struct ProxyState {
    client: Client,
    backends: Arc<Vec<SocketAddr>>,
    next: Arc<AtomicUsize>,
}

impl ProxyState {
    fn next_backend(&self) -> SocketAddr {
        let idx = self.next.fetch_add(1, Ordering::Relaxed) % self.backends.len();
        self.backends[idx]
    }
}
```

> For production load balancing, consider using `tower::balance` or a dedicated
> load balancer like `nginx` or `envoy`. This round-robin is for learning.

## Health checking backends

```rust
async fn health_check(backends: Arc<Vec<SocketAddr>>) -> Vec<SocketAddr> {
    let client = Client::new();
    let mut healthy = Vec::new();

    for backend in backends.iter() {
        let url = format!("http://{}/health", backend);
        match client.get(&url).timeout(Duration::from_secs(2)).send().await {
            Ok(resp) if resp.status().is_success() => healthy.push(*backend),
            _ => tracing::warn!("Backend {} is unhealthy", backend),
        }
    }

    healthy
}

// Run periodically
tokio::spawn(async move {
    let mut interval = tokio::time::interval(Duration::from_secs(10));
    loop {
        interval.tick().await;
        let healthy = health_check(backends.clone()).await;
        *healthy_backends.lock().unwrap() = healthy;
    }
});
```

## WebSocket proxying

WebSockets require special handling—they upgrade from HTTP to a persistent
bidirectional connection:

```rust
use axum::extract::ws::{WebSocket, WebSocketUpgrade};

async fn ws_proxy(
    State(state): State<ProxyState>,
    ws: WebSocketUpgrade,
    req: Request<Body>,
) -> Result<Response, AppError> {
    let path = req.uri().path_and_query()
        .map(|pq| pq.as_str())
        .unwrap_or("/");
    let url = format!("ws://{}{}", state.backend, path);

    Ok(ws.on_upgrade(move |socket| async move {
        // Connect to backend WebSocket
        let (backend_ws, _) = tokio_tungstenite::connect_async(&url)
            .await
            .unwrap();

        // Proxy in both directions
        proxy_ws(socket, backend_ws).await;
    }))
}

async fn proxy_ws(client: WebSocket, backend: WebSocketStream<MaybeTlsStream<TcpStream>>) {
    let (client_tx, client_rx) = client.split();
    let (backend_tx, backend_rx) = backend.split();

    // Forward client → backend
    let c2b = client_rx.forward(backend_tx);

    // Forward backend → client
    // ... requires mapping between tungstenite and axum message types

    tokio::join!(c2b, b2c);
}
```

WebSocket proxying is complex and depends on which WebSocket library you use
(`tokio-tungstenite`, `axum`'s built-in, etc.). The key point: use
`WebSocketUpgrade` to intercept the upgrade, then manually forward messages
between client and backend.

## Production considerations

### `X-Forwarded-For`

Backends behind a proxy see the proxy's IP, not the client's. Add the
`X-Forwarded-For` header:

```rust
// In the proxy handler
let client_ip = req.headers()
    .get("x-forwarded-for")
    .cloned()
    .unwrap_or_else(|| req.extensions().get::<ConnectInfo<SocketAddr>>()
        .map(|addr| addr.0.ip().to_string().parse().unwrap())
        .unwrap_or_else(|| "unknown".parse().unwrap()));

req.headers_mut()
    .insert("x-forwarded-for", client_ip);
```

### Host rewriting

```rust
req.headers_mut()
    .insert("host", state.backend.to_string().parse().unwrap());
```

### Connection pooling

```rust
let client = Client::builder()
    .pool_max_idle_per_host(10)  // keep 10 idle connections per backend
    .pool_idle_timeout(Duration::from_secs(90))
    .build()
    .unwrap();
```

### Timeouts

```rust
let client = Client::builder()
    .connect_timeout(Duration::from_secs(5))
    .timeout(Duration::from_secs(30))
    .build()
    .unwrap();
```

Always set timeouts! A slow backend should not hold resources indefinitely.

### Graceful shutdown

```rust
let token = CancellationToken::new();

// Listen for Ctrl+C
let token_clone = token.clone();
tokio::spawn(async move {
    tokio::signal::ctrl_c().await.unwrap();
    token_clone.cancel();
});

axum::serve(listener, app)
    .with_graceful_shutdown(async move {
        token.cancelled().await;
    })
    .await
    .unwrap();
```

## Exercise 28.1: Build a reverse proxy

1. Forward all requests to a configurable backend.
2. Add `X-Forwarded-For` and `X-Forwarded-Proto` headers.
3. Stream request/response bodies (don't buffer).
4. Add connection pooling and timeouts.
5. Test with a simple backend (your echo server from Chapter 4).

## Exercise 28.2: Multi-backend with health checks

1. Support multiple backends configured via environment variable or config
   file.
2. Implement round-robin load balancing.
3. Periodically health-check backends (every 5 seconds).
4. Remove unhealthy backends; re-add when they recover.
5. Return 503 if no backends are healthy.

## Summary

- Use `reqwest` or `hyper` client for forwarding requests.
- Stream request/response bodies to avoid buffering.
- Add `X-Forwarded-For` and host headers for backend visibility.
- Load balance across multiple backends with health checks.
- WebSocket proxying requires handling the upgrade and message forwarding.
- Always set timeouts, pool connections, and handle graceful shutdown.

**Next: Chapter 29 —** Production checklist: everything you need to think about
before deploying your service to production.
