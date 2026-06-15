# Chapter 20 — Extractors: Consuming the Request

Extractors are how Axum takes apart an HTTP request and hands your handler the
pieces it needs. They're the `FromRequest` trait in action.

## Built-in extractors

### `State<S>` — application state

```rust
use axum::extract::State;

#[derive(Clone)]
struct AppState {
    db_pool: sqlx::PgPool,
}

async fn handler(State(state): State<AppState>) -> impl IntoResponse {
    // state.db_pool...
}
```

`State` requires the router to be parameterized with the state type:
`Router<AppState>`. We'll cover this fully in Chapter 23.

### `Path<T>` — URL path parameters

```rust
use axum::extract::Path;

// Single: /users/42
async fn get_user(Path(id): Path<u64>) -> impl IntoResponse { }

// Multiple: /users/42/posts/7
async fn get_post(Path((user_id, post_id)): Path<(u64, u64)>) -> impl IntoResponse { }

// Named: /users/{org}/{id}
#[derive(serde::Deserialize)]
struct UserPath { org: String, id: u64 }
async fn get_user(Path(path): Path<UserPath>) -> impl IntoResponse { }
```

### `Query<T>` — URL query parameters

```rust
use axum::extract::Query;
use serde::Deserialize;

#[derive(Deserialize)]
struct Pagination {
    page: Option<u64>,
    per_page: Option<u64>,
}

async fn list_users(Query(pagination): Query<Pagination>) -> impl IntoResponse {
    let page = pagination.page.unwrap_or(1);
    let per_page = pagination.per_page.unwrap_or(20);
    format!("Page {page}, {per_page} per page")
}
```

`GET /users?page=3&per_page=50` → `"Page 3, 50 per page"`

- Missing fields with `Option` become `None`.
- Missing required fields produce a `422 Unprocessable Entity` error.
- Lists and nested structs work: `?tags[]=rust&tags[]=async` →

```rust
#[derive(Deserialize)]
struct Filter {
    tags: Option<Vec<String>>,
}
```

### `Json<T>` — JSON request body

```rust
use axum::extract::Json;
use serde::Deserialize;

#[derive(Deserialize)]
struct CreateUser {
    username: String,
    email: String,
}

async fn create_user(Json(payload): Json<CreateUser>) -> impl IntoResponse {
    format!("Created user: {}", payload.username)
}
```

`Json<T>` consumes the request body. The body can only be consumed **once** per
request:

```rust
// ERROR: can't have two body extractors
async fn bad(Json(a): Json<A>, Json(b): Json<B>) { }

// OK: extract the raw body and parse manually if needed
async fn ok(body: String) { }
```

`Json<T>` requires `T: DeserializeOwned + Send + 'static`. JSON parsing errors
become `400 Bad Request` with a message about the parsing failure.

### `Form<T>` — URL-encoded form data

```rust
use axum::extract::Form;

#[derive(Deserialize)]
struct Login {
    username: String,
    password: String,
}

async fn login(Form(data): Form<Login>) -> impl IntoResponse {
    format!("Login: {}", data.username)
}
```

Works like `Json<T>` but for `application/x-www-form-urlencoded` bodies.

### `Bytes` — raw request body

```rust
use axum::body::Bytes;

async fn raw_body(body: Bytes) -> impl IntoResponse {
    format!("Received {} bytes", body.len())
}
```

`Bytes` gives you the raw body without any parsing. It's backed by `bytes::Bytes`
(zero-copy, reference-counted).

### `String` — body as UTF-8 string

```rust
async fn text_body(body: String) -> impl IntoResponse {
    format!("Body: {body}")
}
```

Converts the body to a UTF-8 `String`. Returns `400` if the body is not valid
UTF-8.

### `Request` — the full HTTP request

```rust
use axum::http::Request;
use axum::body::Body;

async fn inspect(req: Request<Body>) -> impl IntoResponse {
    format!("Method: {}, URI: {}", req.method(), req.uri())
}
```

Gives you the raw request. You can consume the body from `Request<Body>`.

### `Method`, `Uri`, `HeaderMap`, `Headers` — request metadata

```rust
use axum::http::{Method, Uri, HeaderMap};
use axum::http::header;

async fn meta(method: Method, uri: Uri, headers: HeaderMap) -> impl IntoResponse {
    let user_agent = headers
        .get(header::USER_AGENT)
        .and_then(|v| v.to_str().ok())
        .unwrap_or("unknown");
    format!("{method} {uri} — User-Agent: {user_agent}")
}
```

These extractors don't consume the body, so they can be combined with body
extractors.

### `Extension<T>` — middleware-injected data

```rust
use axum::Extension;

async fn handler(Extension(trace_id): Extension<String>) -> impl IntoResponse {
    format!("Trace ID: {trace_id}")
}
```

Extensions are injected into the request by middleware (or other extractors)
via `Request::extensions_mut().insert(value)`. Use `AddExtensionLayer` or
`Extension` for passing data between middleware and handlers.

> **When to use `State` vs `Extension`:** `State` is for application-wide
> shared state (database pools, config). `Extension` is for per-request
> metadata set by middleware (trace IDs, user info from auth).

## Extractor ordering

The order of extractor arguments doesn't matter. Axum determines the correct
extraction sequence. But body extractors come last conceptually (since they
consume the body).

## Extractor constraints: body once

You can have **at most one extractor that consumes the request body**:

```rust
// Each of these consumes the body — only one allowed
async fn handler1(body: String) { }
async fn handler2(body: Bytes) { }
async fn handler3(Json(p): Json<Payload>) { }
async fn handler4(Form(f): Form<Data>) { }
async fn handler5(req: Request<Body>) { }  // can then extract body manually
```

If you need to inspect the body and also parse it, use `Bytes` and parse
manually, or use `Request<Body>` and call `axum::body::to_bytes(req.into_body(),
max_size).await`.

## Writing custom extractors

Implement `FromRequest` or `FromRequestParts`:

```rust
use axum::extract::{FromRequest, FromRequestParts};
use axum::http::{Request, request::Parts};
use axum::body::Body;
use std::convert::Infallible;

// Extractor that only needs request metadata (no body)
struct UserAgent(String);

impl<S> FromRequestParts<S> for UserAgent
where
    S: Send + Sync,
{
    type Rejection = Infallible;

    async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
        let ua = parts.headers
            .get(header::USER_AGENT)
            .and_then(|v| v.to_str().ok())
            .unwrap_or("unknown")
            .to_string();
        Ok(UserAgent(ua))
    }
}

// Extractor that needs the body
struct RawJson<T>(T);

impl<S, T> FromRequest<S> for RawJson<T>
where
    T: serde::de::DeserializeOwned,
    S: Send + Sync,
{
    type Rejection = (StatusCode, String);

    async fn from_request(req: Request<Body>, state: &S) -> Result<Self, Self::Rejection> {
        let body = axum::body::to_bytes(req.into_body(), usize::MAX)
            .await
            .map_err(|e| (StatusCode::BAD_REQUEST, e.to_string()))?;
        let value = serde_json::from_slice(&body)
            .map_err(|e| (StatusCode::UNPROCESSABLE_ENTITY, e.to_string()))?;
        Ok(RawJson(value))
    }
}
```

### `FromRequestParts` vs `FromRequest`

- **`FromRequestParts`** — Only needs the request head (method, URI, headers,
  extensions). Does NOT consume the body. Implement this when you can—it leaves
  the body available for other extractors.
- **`FromRequest`** — Needs the full request including the body. Consumes the
  body.

### Rejection types

Your extractor's `Rejection` must implement `IntoResponse` (so Axum can convert
it to an error response). For simple extractors, use `(StatusCode, String)` or
`StatusCode`. For production extractors, define a proper error type.

## Exercise 20.1: Custom header extractor

Write an extractor `RequestId` that:
1. Looks for an `X-Request-Id` header.
2. If present, uses it. If missing, generates a UUID.
3. Injects the request ID into the response as a header.
4. Uses `FromRequestParts` so the body is still available.

Hint: You'll need to modify the request parts in `from_request_parts`. Since
`parts` is `&mut Parts`, you can insert into `parts.extensions`.

## Exercise 20.2: Pagination with defaults

Write a `Pagination` extractor that:
1. Reads `page` and `per_page` query parameters.
2. Defaults to `page=1`, `per_page=20` if missing.
3. Clamps `per_page` to between 1 and 100.
4. Returns a structured error for invalid values (non-numeric, out of range).

## Summary

- Extractors consume the request and build handler arguments.
- `State`, `Path`, `Query`, `Json`, `Form`, `Bytes`, `String`, `Request` are
  the built-in extractors.
- At most one body-consuming extractor per handler.
- `FromRequestParts` for metadata-only extraction; `FromRequest` for full
  request.
- Custom extractors give you type-safe access control, validation, and request
  parsing.

**Next: Chapter 21 —** Responses: everything that `IntoResponse` can do,
including streaming, SSE, and error responses.
