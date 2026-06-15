# Chapter 21 — Responses: Producing Output

Anything that implements `IntoResponse` can be returned from a handler. This
chapter catalogues what's available and how to compose responses.

## `IntoResponse` — the trait

```rust
pub trait IntoResponse {
    fn into_response(self) -> Response<Body>;
}
```

One method, no async, no allocations required. The compiler and Axum handle the
rest.

## Primitive response types

### Strings and string slices

```rust
async fn text() -> &'static str {
    "Hello, world!"
}

async fn owned_text() -> String {
    format!("Hello at {}", chrono::Utc::now())
}
```

Both become `text/plain; charset=utf-8` responses.

### Status codes

```rust
async fn no_content() -> StatusCode {
    StatusCode::NO_CONTENT
}

async fn not_found() -> (StatusCode, &'static str) {
    (StatusCode::NOT_FOUND, "Nothing to see here")
}
```

### HTML

```rust
use axum::response::Html;

async fn page() -> Html<&'static str> {
    Html("<h1>Hello, world!</h1>")
}
```

`Html<T>` wraps any `T: Into<Body>` and sets `Content-Type: text/html`.

## JSON responses

```rust
use axum::Json;
use serde::Serialize;

#[derive(Serialize)]
struct User {
    id: u64,
    name: String,
}

async fn get_user() -> Json<User> {
    Json(User { id: 1, name: "Alice".into() })
}
```

`Json<T>` wraps any `T: Serialize` and sets `Content-Type: application/json`.

## Tuple compositions

You can combine status codes, headers, and body types using tuples:

```rust
use axum::http::{StatusCode, HeaderMap, header};

// StatusCode + body
async fn created() -> (StatusCode, &'static str) {
    (StatusCode::CREATED, "Resource created")
}

// StatusCode + headers + body
async fn with_headers() -> (StatusCode, HeaderMap, &'static str) {
    let mut headers = HeaderMap::new();
    headers.insert(header::CACHE_CONTROL, "no-cache".parse().unwrap());
    (StatusCode::OK, headers, "Response with custom headers")
}

// StatusCode + Json
async fn json_with_status() -> (StatusCode, Json<User>) {
    (StatusCode::CREATED, Json(User { id: 2, name: "Bob".into() }))
}
```

This works because Axum implements `IntoResponse` for tuples up to 16 elements
where each element implements `IntoResponseParts` (status, headers) or
`IntoResponse` (body). The status and headers are applied first, then the body.

## `impl IntoResponse`

When different branches return different types:

```rust
async fn maybe_user(id: u64) -> impl IntoResponse {
    if id == 0 {
        (StatusCode::NOT_FOUND, "No user 0")
    } else {
        Json(User { id, name: format!("User {id}") })
    }
}
```

`impl IntoResponse` erases the concrete type. Each branch can return a
different type, as long as both implement `IntoResponse`.

> **Performance note:** `impl IntoResponse` may cause allocation (boxing) in
> some cases. For hot paths, return a single concrete type.

## Custom response type

Rather than `impl IntoResponse` everywhere, define your own:

```rust
enum ApiResponse {
    Ok(serde_json::Value),
    Created { id: u64 },
    NotFound(String),
}

impl IntoResponse for ApiResponse {
    fn into_response(self) -> Response<Body> {
        match self {
            ApiResponse::Ok(data) => {
                (StatusCode::OK, Json(data)).into_response()
            }
            ApiResponse::Created { id } => {
                (StatusCode::CREATED, Json(serde_json::json!({"id": id}))).into_response()
            }
            ApiResponse::NotFound(msg) => {
                (StatusCode::NOT_FOUND, Json(serde_json::json!({"error": msg}))).into_response()
            }
        }
    }
}
```

Now all handlers return `ApiResponse`. The response format is centralized and
consistent.

## Streaming responses

For large responses, stream the body:

```rust
use axum::body::Body;
use axum::response::Response;
use tokio_stream::StreamExt;
use futures::stream;

async fn stream_data() -> Response {
    let stream = stream::iter(0..10)
        .map(|i| Ok::<_, std::convert::Infallible>(format!("chunk {i}\n")));

    Response::builder()
        .header("content-type", "text/plain")
        .body(Body::from_stream(stream))
        .unwrap()
}
```

`Body::from_stream` takes a `Stream<Item = Result<Bytes / String / Vec<u8>, Error>>`.

## Server-Sent Events (SSE)

```rust
use axum::response::sse::{Event, Sse};
use tokio_stream::StreamExt;
use futures::stream;

async fn sse_handler() -> Sse<impl Stream<Item = Result<Event, std::convert::Infallible>>> {
    let stream = stream::iter(0..5)
        .map(|i| {
            Ok(Event::default()
                .data(format!("message {i}"))
                .event("tick"))
        });

    Sse::new(stream).keep_alive(
        axum::response::sse::KeepAlive::new()
            .interval(Duration::from_secs(1))
            .text("keep-alive-text"),
    )
}
```

`Sse` sets the correct headers (`Content-Type: text/event-stream`,
`Cache-Control: no-cache`) and handles SSE framing.

### SSE events

```rust
Event::default()
    .data("hello")              // one data line
    .event("custom-event")      // event type
    .id("42")                   // last event ID
    .retry(Duration::from_secs(3)) // reconnection time
```

## Redirects

```rust
use axum::response::Redirect;

async fn old_path() -> Redirect {
    Redirect::permanent("/new-path")
}

async fn temporary() -> Redirect {
    Redirect::temporary("/temp-path")
}
```

`Redirect::permanent` → 308 Permanent Redirect.
`Redirect::temporary` → 307 Temporary Redirect.
`Redirect::to` → 303 See Other.

## `IntoResponseParts` for headers and status

If you need to set response headers from a helper:

```rust
use axum::response::{IntoResponseParts, ResponseParts};

struct CustomHeader(String);

impl IntoResponseParts for CustomHeader {
    type Error = std::convert::Infallible;

    fn into_response_parts(self, mut parts: ResponseParts) -> Result<ResponseParts, Self::Error> {
        parts.headers_mut().insert(
            "x-custom",
            self.0.parse().unwrap(),
        );
        Ok(parts)
    }
}

// Usage:
async fn handler() -> (CustomHeader, &'static str) {
    (CustomHeader("my-value".into()), "Hello")
}
```

## Exercise 21.1: Unified API response type

Define an `ApiResponse<T>` enum with:
- `Success(T)` (200 OK)
- `Created(T)` (201 Created)
- `NotFound(String)` (404)
- `BadRequest(String)` (400)
- `InternalError(String)` (500)

Implement `IntoResponse` so the JSON response always looks like:
```json
{"status": "success", "data": ...}
// or
{"status": "error", "message": "..."}
```

## Exercise 21.2: CSV export stream

Build an endpoint that streams a CSV file:
1. Generate 100,000 rows of data.
2. Stream each row as it's generated (don't build the whole CSV in memory).
3. Set appropriate headers (`Content-Type: text/csv`,
   `Content-Disposition: attachment; filename="data.csv"`).

## Summary

- Anything that implements `IntoResponse` can be returned from a handler.
- `Html`, `Json`, tuples, `StatusCode`, `Response`, `Sse`, `Redirect` are
  built-in.
- `impl IntoResponse` for handlers with multiple return types.
- Custom response enums centralize response format.
- `Body::from_stream` for streaming; `Sse` for server-sent events.
- `IntoResponseParts` for reusable header/status modifiers.

**Next: Chapter 22 —** Error handling: how `Result<T, E>` integrates with
`IntoResponse`, rejection customization, and structured error responses.
