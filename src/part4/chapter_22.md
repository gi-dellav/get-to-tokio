# Chapter 22 — Error Handling

Errors happen. Networks fail, databases reject queries, users send bad JSON.
Axum integrates error handling into the type system: if your handler returns
`Result<T, E>` where both `T` and `E` implement `IntoResponse`, errors become
responses automatically.

## `Result<T, E>` as a response

```rust
async fn might_fail() -> Result<String, StatusCode> {
    if everything_ok() {
        Ok("Success!".into())
    } else {
        Err(StatusCode::INTERNAL_SERVER_ERROR)
    }
}
```

`Result<T, E>` implements `IntoResponse` when both `T` and `E` implement
`IntoResponse`:
- `Ok(t)` → `t.into_response()`
- `Err(e)` → `e.into_response()`

### With `anyhow::Error`

```rust
use anyhow::Context;

async fn fetch_user(Path(id): Path<u64>) -> Result<Json<User>, anyhow::Error> {
    let user = db::get_user(id)
        .await
        .context("Failed to fetch user")?;
    Ok(Json(user))
}
```

`anyhow::Error` implements `IntoResponse` with a `500 Internal Server Error`
and a generic message. For production, you probably want more control.

## Custom error types

```rust
use axum::response::{IntoResponse, Response};
use axum::http::StatusCode;

enum AppError {
    NotFound(String),
    BadRequest(String),
    Unauthorized,
    Internal(anyhow::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, message) = match self {
            AppError::NotFound(msg) => (StatusCode::NOT_FOUND, msg),
            AppError::BadRequest(msg) => (StatusCode::BAD_REQUEST, msg),
            AppError::Unauthorized => (StatusCode::UNAUTHORIZED, "Unauthorized".into()),
            AppError::Internal(err) => (
                StatusCode::INTERNAL_SERVER_ERROR,
                format!("Internal error: {err:#}"),
            ),
        };

        (status, Json(serde_json::json!({
            "error": message
        }))).into_response()
    }
}

impl<E> From<E> for AppError
where
    E: Into<anyhow::Error>,
{
    fn from(err: E) -> Self {
        AppError::Internal(err.into())
    }
}
```

Now handlers return `Result<T, AppError>`:

```rust
async fn get_user(Path(id): Path<u64>) -> Result<Json<User>, AppError> {
    let user = db::get_user(id).await?;  // `?` converts to AppError
    Ok(Json(user))
}
```

The `From<anyhow::Error>` impl lets `?` auto-convert any `Error` into
`AppError::Internal`.

## Using `thiserror` for structured errors

```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum AppError {
    #[error("not found: {0}")]
    NotFound(String),

    #[error("bad request: {0}")]
    BadRequest(String),

    #[error("unauthorized")]
    Unauthorized,

    #[error(transparent)]
    Internal(#[from] anyhow::Error),
}
```

`thiserror` derives `Display` and `Error` for your enum. Combined with the
`IntoResponse` impl above, you get structured error handling with minimal
boilerplate.

## Rejection handling

When an extractor fails (bad JSON, invalid path parameter, missing query
field), it returns a **rejection** that Axum converts to a response:

```rust
// Default rejection response:
// 422 Unprocessable Entity
// "Failed to deserialize query string: missing field `page`"
```

You can customize this:

```rust
use axum::extract::rejection::QueryRejection;

async fn handle_query_error(rejection: QueryRejection) -> (StatusCode, String) {
    match rejection {
        QueryRejection::FailedToDeserializeQueryString(err) => {
            (StatusCode::BAD_REQUEST, format!("Invalid query: {}", err))
        }
        _ => (StatusCode::BAD_REQUEST, "Bad query".into()),
    }
}
```

Then use `Router::route_layer` with a custom error handler (see Chapter 24), or
use `.fallback()` with a handler that matches rejection types.

## `JsonRejection` handling

```rust
use axum::extract::rejection::JsonRejection;

async fn handle_json_error(rejection: JsonRejection) -> (StatusCode, String) {
    match rejection {
        JsonRejection::JsonDataError(err) => {
            (StatusCode::UNPROCESSABLE_ENTITY, format!("Invalid JSON: {}", err))
        }
        JsonRejection::JsonSyntaxError(err) => {
            (StatusCode::BAD_REQUEST, format!("Malformed JSON: {}", err))
        }
        JsonRejection::MissingJsonContentType(_) => {
            (StatusCode::BAD_REQUEST, "Missing Content-Type: application/json".into())
        }
        _ => (StatusCode::BAD_REQUEST, format!("{rejection}")),
    }
}
```

> **Note:** Rejection types like `JsonRejection` are available as extractors
> themselves. You can write a fallback handler that takes `JsonRejection`.

## Problem Details (RFC 7807)

For REST APIs, consider using the Problem Details format:

```rust
#[derive(Serialize)]
struct ProblemDetail {
    #[serde(rename = "type")]
    type_: String,
    title: String,
    status: u16,
    detail: String,
    instance: Option<String>,
}

impl AppError {
    fn to_problem(&self) -> ProblemDetail {
        match self {
            AppError::NotFound(msg) => ProblemDetail {
                type_: "https://api.example.com/errors/not-found".into(),
                title: "Resource Not Found".into(),
                status: 404,
                detail: msg.clone(),
                instance: None,
            },
            // ...
        }
    }
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let problem = self.to_problem();
        let status = StatusCode::from_u16(problem.status).unwrap();
        (status, Json(problem)).into_response()
    }
}
```

Response:
```json
{
  "type": "https://api.example.com/errors/not-found",
  "title": "Resource Not Found",
  "status": 404,
  "detail": "User with id 42 not found"
}
```

## `Infallible` for handlers that never fail

```rust
use std::convert::Infallible;

async fn always_works() -> Result<Json<User>, Infallible> {
    Ok(Json(User { id: 1, name: "Alice".into() }))
}
```

`Infallible` implements `IntoResponse` (it can never be constructed, so the
`Err` branch is unreachable). Use this to signal that a handler never fails.

## Exercise 22.1: Consistent error responses

Build an error handling system where:
1. All errors produce JSON in this format: `{"error": {"code": "...", "message": "..."}}`.
2. Error codes are machine-readable (e.g., `USER_NOT_FOUND`, `VALIDATION_ERROR`).
3. The error type implements `From<sqlx::Error>`, `From<serde_json::Error>`,
   and `From<anyhow::Error>`.
4. Internal errors log the full error but only expose a generic message to the
   client.

## Exercise 22.2: Input validation

Write a `ValidJson<T>` extractor that:
1. Extracts `Json<T>`.
2. Runs a validation function `Fn(&T) -> Result<(), String>`.
3. Returns a structured validation error response on failure.
4. Works as: `async fn handler(ValidJson(user): ValidJson<CreateUser>)`.

## Summary

- `Result<T, E>` in handlers: `Ok` and `Err` both become responses.
- Custom error types with `IntoResponse` give you consistent error formatting.
- `thiserror` + `IntoResponse` = clean error handling.
- Rejection types (`JsonRejection`, `QueryRejection`) let you customize
  extractor error responses.
- Problem Details (RFC 7807) for REST APIs.
- `Infallible` for handlers that never error.

**Next: Chapter 23 —** Application state: `Router::with_state`, `State`,
`FromRef` for substate, and patterns for shared database pools and config.
