# Chapter 25 — Testing Axum Applications

Testing HTTP handlers shouldn't require starting a real server. Axum provides
tools to test your entire application in-process: no TCP, no ports, just
function calls.

## The core idea: `Router` is a `Service`

Since `Router<S>` implements `Service<Request<Body>>`, you can send it a
request and await a response—just like a real HTTP client, but entirely
in-memory:

```rust
use axum::{Router, routing::get};
use tower::ServiceExt;  // for oneshot()
use axum::http::{Request, StatusCode};
use axum::body::Body;

#[tokio::test]
async fn test_hello() {
    let app = Router::new()
        .route("/", get(|| async { "hello" }));

    let response = app
        .oneshot(Request::builder().uri("/").body(Body::empty()).unwrap())
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::OK);

    let body = axum::body::to_bytes(response.into_body(), usize::MAX)
        .await
        .unwrap();
    assert_eq!(&body[..], b"hello");
}
```

`oneshot` calls `ready().await?.call(req).await?`—the full Tower lifecycle.

## Test helpers (experimental)

Axum provides test helpers behind the `testing` feature flag (or included by
default in recent versions):

```rust
use axum::test_helpers::TestClient;

#[tokio::test]
async fn test_with_client() {
    let app = Router::new()
        .route("/", get(|| async { "hello" }));

    let client = TestClient::new(app);

    let response = client.get("/").send().await;
    assert_eq!(response.status(), StatusCode::OK);
    assert_eq!(response.text().await, "hello");
}
```

`TestClient::new(app)` wraps the router and provides an ergonomic API:
- `client.get(uri)`, `client.post(uri)`, etc.
- `.send()` executes the request and returns a response.
- `.text()`, `.json::<T>()`, `.bytes()` on the response.

> **Note:** `TestClient` is behind a feature flag in some Axum versions. Check
> the docs for your version. If unavailable, use `oneshot` directly—it's just
> as good.

## Testing with state

```rust
#[tokio::test]
async fn test_with_state() {
    let state = AppState::test();  // test fixture
    let app = Router::new()
        .route("/users", get(list_users))
        .with_state(state);

    let response = app
        .oneshot(Request::builder().uri("/users").body(Body::empty()).unwrap())
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::OK);
}
```

For stateful tests, create a test fixture:

```rust
impl AppState {
    async fn test() -> Self {
        // Use an in-memory database, or a test database
        let pool = sqlx::PgPool::connect(&test_database_url()).await.unwrap();
        sqlx::migrate!().run(&pool).await.unwrap();
        AppState { db: pool }
    }
}
```

## Testing JSON APIs

```rust
use axum::Json;
use serde_json::{json, Value};

#[tokio::test]
async fn test_create_user() {
    let app = Router::new()
        .route("/users", post(create_user))
        .with_state(AppState::test());

    let response = app
        .oneshot(
            Request::builder()
                .method("POST")
                .uri("/users")
                .header("content-type", "application/json")
                .body(Body::from(json!({
                    "name": "Alice",
                    "email": "alice@example.com"
                }).to_string()))
                .unwrap(),
        )
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::CREATED);

    let body = axum::body::to_bytes(response.into_body(), usize::MAX)
        .await
        .unwrap();
    let user: Value = serde_json::from_slice(&body).unwrap();
    assert_eq!(user["name"], "Alice");
}
```

## Testing extractors in isolation

You can test custom extractors directly:

```rust
use axum::extract::FromRequestParts;
use axum::http::request::Parts;

#[tokio::test]
async fn test_user_agent_extractor() {
    let mut parts = Parts::default();
    parts.headers.insert(
        "user-agent",
        "test-agent/1.0".parse().unwrap(),
    );

    let ua = UserAgent::from_request_parts(&mut parts, &())
        .await
        .unwrap();

    assert_eq!(ua.0, "test-agent/1.0");
}
```

No request building needed—just the parts.

## Testing middleware

```rust
use axum::{middleware, body::Body, http::Request};
use tower::ServiceExt;

#[tokio::test]
async fn test_timing_middleware() {
    let app = Router::new()
        .route("/", get(|| async { "ok" }))
        .layer(middleware::from_fn(timing_middleware));

    let response = app
        .oneshot(Request::builder().uri("/").body(Body::empty()).unwrap())
        .await
        .unwrap();

    assert!(response.headers().contains_key("x-request-duration-ms"));
}
```

## Testing error responses

```rust
#[tokio::test]
async fn test_404() {
    let app = Router::new()
        .route("/known", get(|| async { "ok" }))
        .fallback(|| async { (StatusCode::NOT_FOUND, "Not found") });

    let response = app
        .oneshot(Request::builder().uri("/unknown").body(Body::empty()).unwrap())
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::NOT_FOUND);
}
```

## Integration tests with a real server

Sometimes you want to test with an actual HTTP server:

```rust
#[tokio::test]
async fn test_real_server() {
    let app = Router::new().route("/", get(|| async { "hello" }));

    let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
    let addr = listener.local_addr().unwrap();

    tokio::spawn(async move {
        axum::serve(listener, app).await.unwrap();
    });

    // Give the server a moment to start
    tokio::time::sleep(Duration::from_millis(10)).await;

    let response = reqwest::get(format!("http://{}", addr)).await.unwrap();
    assert_eq!(response.status(), 200);
    assert_eq!(response.text().await.unwrap(), "hello");
}
```

Use `127.0.0.1:0` for an OS-assigned port. Read `listener.local_addr()` to
find out which port was assigned.

## Test organization

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use axum::Router;
    use tower::ServiceExt;

    fn test_app() -> Router {
        Router::new()
            .route("/health", get(health))
            .with_state(AppState::test())
    }

    #[tokio::test]
    async fn health_returns_ok() {
        let app = test_app();
        let resp = app
            .oneshot(Request::builder().uri("/health").body(Body::empty()).unwrap())
            .await
            .unwrap();
        assert_eq!(resp.status(), StatusCode::OK);
    }
}
```

Extract a `test_app()` factory function. Each test gets a fresh app instance.

## Exercise 25.1: Write tests for a CRUD API

Take the blog API from Chapter 19's exercise:
1. Write tests for creating a post (verify 201 + response body).
2. Write tests for listing posts (verify 200 + array).
3. Write tests for getting a non-existent post (verify 404).
4. Write tests for updating a post (verify 200 + updated fields).
5. Write tests for deleting a post (verify 204 + subsequent 404).

## Exercise 25.2: Test the auth middleware

1. Create a router with an auth middleware that checks for a `Bearer` token.
2. Write a test that passes (valid token → 200).
3. Write a test that fails (no token → 401).
4. Write a test that fails (invalid token → 403).

## Summary

- Test Axum apps by calling `.oneshot(request)` on the router—no server needed.
- `TestClient` provides an ergonomic API (if available).
- Test extractors in isolation with `from_request_parts`.
- Test middleware by asserting on response headers/status.
- Integration tests with a real server use `127.0.0.1:0` and `reqwest`.

**End of Part IV.** You can now build, test, and deploy Axum applications with
confidence. Part V puts it all together with full worked examples.

**Next: Chapter 26 —** The Todos API: a complete CRUD application from scratch.
