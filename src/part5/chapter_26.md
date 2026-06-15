# Chapter 26 — The Todos API

Time to build a complete CRUD application. We'll implement a Todos API with an
in-memory store (then switch to Postgres), proper error handling, middleware,
and tests. This is the culmination of everything you've learned.

## Project structure

```
todos/
├── Cargo.toml
├── src/
│   ├── main.rs
│   ├── error.rs
│   ├── model.rs
│   ├── store.rs
│   ├── handlers.rs
│   ├── router.rs
│   └── tests/
│       └── integration.rs
```

## The data model

```rust
// model.rs
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Todo {
    pub id: u64,
    pub title: String,
    pub completed: bool,
}

#[derive(Debug, Deserialize)]
pub struct CreateTodo {
    pub title: String,
}

#[derive(Debug, Deserialize)]
pub struct UpdateTodo {
    pub title: Option<String>,
    pub completed: Option<bool>,
}
```

`CreateTodo` and `UpdateTodo` are the request bodies. They're partial—you
don't send `id` or `completed` when creating, and `UpdateTodo` has optional
fields for partial updates.

## The store trait

```rust
// store.rs
use async_trait::async_trait;
use crate::model::{Todo, CreateTodo, UpdateTodo};
use crate::error::AppError;

#[async_trait]
pub trait TodoStore: Clone + Send + Sync + 'static {
    async fn list(&self) -> Result<Vec<Todo>, AppError>;
    async fn get(&self, id: u64) -> Result<Todo, AppError>;
    async fn create(&self, input: CreateTodo) -> Result<Todo, AppError>;
    async fn update(&self, id: u64, input: UpdateTodo) -> Result<Todo, AppError>;
    async fn delete(&self, id: u64) -> Result<(), AppError>;
}
```

Using `async_trait` for `async fn` in traits. This lets us swap
implementations (in-memory for tests, Postgres for production).

## In-memory store

```rust
// store.rs (continued)
use std::sync::{Arc, Mutex};
use std::collections::HashMap;

#[derive(Clone)]
pub struct InMemoryStore {
    data: Arc<Mutex<HashMap<u64, Todo>>>,
    next_id: Arc<Mutex<u64>>,
}

impl InMemoryStore {
    pub fn new() -> Self {
        InMemoryStore {
            data: Arc::new(Mutex::new(HashMap::new())),
            next_id: Arc::new(Mutex::new(1)),
        }
    }
}

#[async_trait]
impl TodoStore for InMemoryStore {
    async fn list(&self) -> Result<Vec<Todo>, AppError> {
        let data = self.data.lock().unwrap();
        let mut todos: Vec<Todo> = data.values().cloned().collect();
        todos.sort_by_key(|t| t.id);
        Ok(todos)
    }

    async fn get(&self, id: u64) -> Result<Todo, AppError> {
        let data = self.data.lock().unwrap();
        data.get(&id)
            .cloned()
            .ok_or_else(|| AppError::NotFound(format!("Todo {id} not found")))
    }

    async fn create(&self, input: CreateTodo) -> Result<Todo, AppError> {
        let mut next_id = self.next_id.lock().unwrap();
        let id = *next_id;
        *next_id += 1;
        drop(next_id);  // release lock before .await

        let todo = Todo {
            id,
            title: input.title,
            completed: false,
        };

        let mut data = self.data.lock().unwrap();
        data.insert(id, todo.clone());
        Ok(todo)
    }

    async fn update(&self, id: u64, input: UpdateTodo) -> Result<Todo, AppError> {
        let mut data = self.data.lock().unwrap();
        let todo = data.get_mut(&id)
            .ok_or_else(|| AppError::NotFound(format!("Todo {id} not found")))?;

        if let Some(title) = input.title {
            todo.title = title;
        }
        if let Some(completed) = input.completed {
            todo.completed = completed;
        }

        Ok(todo.clone())
    }

    async fn delete(&self, id: u64) -> Result<(), AppError> {
        let mut data = self.data.lock().unwrap();
        data.remove(&id)
            .map(|_| ())
            .ok_or_else(|| AppError::NotFound(format!("Todo {id} not found")))
    }
}
```

Notice the `drop(next_id)` before the second lock acquisition—we release the
lock before the `.await`-free section. There are no `.await`s in these
methods, so it's safe, but the pattern is good practice.

## Error handling

```rust
// error.rs
use axum::response::{IntoResponse, Response};
use axum::http::StatusCode;
use axum::Json;
use serde_json::json;

#[derive(Debug, thiserror::Error)]
pub enum AppError {
    #[error("not found: {0}")]
    NotFound(String),

    #[error("bad request: {0}")]
    BadRequest(String),

    #[error("internal: {0}")]
    Internal(#[from] anyhow::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, code, message) = match &self {
            AppError::NotFound(msg) => (StatusCode::NOT_FOUND, "NOT_FOUND", msg.clone()),
            AppError::BadRequest(msg) => (StatusCode::BAD_REQUEST, "BAD_REQUEST", msg.clone()),
            AppError::Internal(_) => (
                StatusCode::INTERNAL_SERVER_ERROR,
                "INTERNAL",
                "Internal server error".into(),
            ),
        };

        let body = Json(json!({
            "error": {
                "code": code,
                "message": message,
            }
        }));

        (status, body).into_response()
    }
}
```

## Handlers

```rust
// handlers.rs
use axum::{
    extract::{Path, State},
    Json,
    http::StatusCode,
};
use crate::model::{Todo, CreateTodo, UpdateTodo};
use crate::store::TodoStore;
use crate::error::AppError;

pub async fn list_todos<S: TodoStore>(
    State(store): State<S>,
) -> Result<Json<Vec<Todo>>, AppError> {
    let todos = store.list().await?;
    Ok(Json(todos))
}

pub async fn get_todo<S: TodoStore>(
    State(store): State<S>,
    Path(id): Path<u64>,
) -> Result<Json<Todo>, AppError> {
    let todo = store.get(id).await?;
    Ok(Json(todo))
}

pub async fn create_todo<S: TodoStore>(
    State(store): State<S>,
    Json(input): Json<CreateTodo>,
) -> Result<(StatusCode, Json<Todo>), AppError> {
    if input.title.trim().is_empty() {
        return Err(AppError::BadRequest("Title cannot be empty".into()));
    }
    let todo = store.create(input).await?;
    Ok((StatusCode::CREATED, Json(todo)))
}

pub async fn update_todo<S: TodoStore>(
    State(store): State<S>,
    Path(id): Path<u64>,
    Json(input): Json<UpdateTodo>,
) -> Result<Json<Todo>, AppError> {
    let todo = store.update(id, input).await?;
    Ok(Json(todo))
}

pub async fn delete_todo<S: TodoStore>(
    State(store): State<S>,
    Path(id): Path<u64>,
) -> Result<StatusCode, AppError> {
    store.delete(id).await?;
    Ok(StatusCode::NO_CONTENT)
}
```

Handlers are generic over the store trait. This means you can swap
implementations without changing any handler code.

## The router

```rust
// router.rs
use axum::{Router, routing::get};
use tower_http::{
    trace::TraceLayer,
    cors::CorsLayer,
    compression::CompressionLayer,
};
use crate::store::TodoStore;
use crate::handlers;

pub fn create_router<S: TodoStore>(store: S) -> Router {
    Router::new()
        .route("/todos", get(handlers::list_todos::<S>).post(handlers::create_todo::<S>))
        .route("/todos/{id}", get(handlers::get_todo::<S>)
            .put(handlers::update_todo::<S>)
            .delete(handlers::delete_todo::<S>))
        .layer(CompressionLayer::new())
        .layer(CorsLayer::permissive())
        .layer(TraceLayer::new_for_http())
        .with_state(store)
}
```

## `main.rs`

```rust
// main.rs
mod error;
mod model;
mod store;
mod handlers;
mod router;

use tokio::net::TcpListener;
use store::InMemoryStore;

#[tokio::main]
async fn main() {
    tracing_subscriber::fmt::init();

    let store = InMemoryStore::new();

    // Seed some data
    store.create(model::CreateTodo { title: "Learn Rust".into() }).await.unwrap();
    store.create(model::CreateTodo { title: "Learn Tokio".into() }).await.unwrap();

    let app = router::create_router(store);
    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();

    tracing::info!("Listening on http://127.0.0.1:3000");
    axum::serve(listener, app).await.unwrap();
}
```

## Tests

```rust
// tests/integration.rs (or in src/tests/)
#[cfg(test)]
mod tests {
    use super::*;
    use axum::body::Body;
    use axum::http::{Request, StatusCode};
    use tower::ServiceExt;
    use serde_json::{json, Value};

    fn test_app() -> Router {
        let store = InMemoryStore::new();
        crate::router::create_router(store)
    }

    #[tokio::test]
    async fn list_todos_returns_empty() {
        let app = test_app();
        let response = app
            .oneshot(Request::builder().uri("/todos").body(Body::empty()).unwrap())
            .await
            .unwrap();
        assert_eq!(response.status(), StatusCode::OK);
    }

    #[tokio::test]
    async fn create_and_get_todo() {
        let app = test_app();

        // Create
        let response = app
            .clone()
            .oneshot(
                Request::builder()
                    .method("POST")
                    .uri("/todos")
                    .header("content-type", "application/json")
                    .body(Body::from(json!({"title": "Test todo"}).to_string()))
                    .unwrap(),
            )
            .await
            .unwrap();
        assert_eq!(response.status(), StatusCode::CREATED);

        let body = axum::body::to_bytes(response.into_body(), usize::MAX).await.unwrap();
        let todo: Value = serde_json::from_slice(&body).unwrap();
        let id = todo["id"].as_u64().unwrap();

        // Get
        let response = app
            .oneshot(Request::builder().uri(format!("/todos/{id}")).body(Body::empty()).unwrap())
            .await
            .unwrap();
        assert_eq!(response.status(), StatusCode::OK);
    }

    #[tokio::test]
    async fn delete_todo_not_found() {
        let app = test_app();
        let response = app
            .oneshot(
                Request::builder()
                    .method("DELETE")
                    .uri("/todos/999")
                    .body(Body::empty())
                    .unwrap(),
            )
            .await
            .unwrap();
        assert_eq!(response.status(), StatusCode::NOT_FOUND);
    }
}
```

## Switching to Postgres

The beauty of the trait-based store: to switch to Postgres, implement
`TodoStore` for a `PgStore`:

```rust
#[derive(Clone)]
pub struct PgStore {
    pool: sqlx::PgPool,
}

#[async_trait]
impl TodoStore for PgStore {
    async fn list(&self) -> Result<Vec<Todo>, AppError> {
        let todos = sqlx::query_as!(Todo, "SELECT id, title, completed FROM todos ORDER BY id")
            .fetch_all(&self.pool)
            .await?;
        Ok(todos)
    }

    async fn get(&self, id: u64) -> Result<Todo, AppError> {
        sqlx::query_as!(Todo, "SELECT id, title, completed FROM todos WHERE id = $1", id as i64)
            .fetch_optional(&self.pool)
            .await?
            .ok_or_else(|| AppError::NotFound(format!("Todo {id} not found")))
    }

    async fn create(&self, input: CreateTodo) -> Result<Todo, AppError> {
        let todo = sqlx::query_as!(
            Todo,
            "INSERT INTO todos (title, completed) VALUES ($1, false) RETURNING id, title, completed",
            input.title
        )
            .fetch_one(&self.pool)
            .await?;
        Ok(todo)
    }

    // ... update, delete
}
```

The handlers and router don't change at all. This is the power of abstracting
behind a trait.

## Middleware stack

For production, add the middleware stack from Chapter 24:

```rust
fn create_router<S: TodoStore>(store: S) -> Router {
    Router::new()
        .route("/todos", get(list_todos::<S>).post(create_todo::<S>))
        .route("/todos/{id}", get(get_todo::<S>)
            .put(update_todo::<S>)
            .delete(delete_todo::<S>))
        .layer(ConcurrencyLimitLayer::new(100))
        .layer(TimeoutLayer::new(Duration::from_secs(10)))
        .layer(RequestBodyLimitLayer::new(1024 * 1024))  // 1 MiB
        .layer(CompressionLayer::new())
        .layer(CorsLayer::permissive())
        .layer(TraceLayer::new_for_http())
        .with_state(store)
}
```

## Exercise 26.1: Complete the Todos API

Implement the full Todos API:
1. In-memory store (done above—fill in the details).
2. Input validation (title length, etc.).
3. Pagination for the list endpoint (`GET /todos?page=1&per_page=20`).
4. Filtering by `completed` status (`GET /todos?completed=true`).
5. Tests for all endpoints including edge cases.

## Exercise 26.2: Postgres migration

1. Add `sqlx` to dependencies.
2. Write migrations for the `todos` table.
3. Implement `PgStore`.
4. Write integration tests using a test database.

## Summary

- Trait-based stores let you swap implementations without changing handlers.
- Handlers are generic over the store trait (use turbofish `::<S>` in routes).
- In-memory stores use `Arc<Mutex<HashMap>>`—remember to drop guards before
  `.await`.
- Postgres stores use `sqlx` with `query_as!` for compile-time checked queries.
- Test by creating a router and calling `.oneshot()`.

**Next: Chapter 27 —** Authentication with JWT: middleware-based auth,
`FromRequest` for typed user extraction, and token refresh.
