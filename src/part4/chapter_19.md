# Chapter 19 — Routing

The router is the central nervous system of an Axum application. It maps
incoming requests to handlers, extracts path parameters, and composes
sub-routers. Let's master it.

## Method routing

Axum provides one function per HTTP method:

```rust
use axum::{Router, routing::{get, post, put, delete, patch, head, options, trace}};

let app = Router::new()
    .route("/resource", get(list).post(create))
    .route("/resource/{id}", get(get_one).put(update).delete(delete))
    .route("/resource/{id}/options", options(handle_options));
```

- `get`, `post`, etc. — match only that method.
- `any` — matches any HTTP method.
- Methodless `.route()` — matches all methods (rarely used; prefer `any`).

### Method fallback

If no method matches, Axum returns `405 Method Not Allowed` automatically,
including an `Allow` header listing the allowed methods.

## Path parameters

```rust
use axum::extract::Path;

async fn get_user(Path(id): Path<u64>) -> String {
    format!("User ID: {}", id)
}

async fn get_asset(Path((bucket, key)): Path<(String, String)>) -> String {
    format!("Bucket: {bucket}, Key: {key}")
}
```

Route: `/users/{id}`, `/assets/{bucket}/{key}`

Path parameters are extracted via `serde::Deserialize` (for tuples and custom
types) or `std::str::FromStr` (for primitives like `u64`, `String`, `Uuid`).

### Custom path types

```rust
#[derive(serde::Deserialize)]
struct UserPath {
    org: String,
    id: u64,
}

async fn get_user(Path(path): Path<UserPath>) -> String {
    format!("Org: {}, ID: {}", path.org, path.id)
}
```

Route: `/users/{org}/{id}`

The `UserPath` struct must implement `serde::Deserialize`. The field names must
match the path parameter names.

### Wildcards and catch-all

```rust
async fn catch_all(Path(path): Path<String>) -> String {
    format!("You requested: /{}", path)
}

let app = Router::new()
    .route("/static/{*path}", get(serve_static));
```

`{*path}` captures everything after `/static/`, including slashes. The path
extractor gets the full captured string.

## Nested routers

```rust
let user_routes = Router::new()
    .route("/", get(list_users))
    .route("/{id}", get(get_user));

let app = Router::new()
    .route("/", get(home))
    .nest("/users", user_routes)
    .nest("/admin", admin_routes);
```

`/users` and `/users/42` are handled by `user_routes`. Nested routers can have
their own state (via `Router<S>`), middleware, and fallbacks.

### `nest` vs `merge`

- **`nest("/prefix", router)`** — Prepends the prefix to all routes in the
  sub-router. `/prefix/foo` matches `router`'s `/foo` route.
- **`merge(router)`** — Merges routes without a prefix. Routes from both
  routers are at the same level.

```rust
let app = Router::new()
    .route("/a", get(handler_a))
    .merge(Router::new().route("/b", get(handler_b)));
// Now both /a and /b are handled
```

### `nest_service` — nest a `Service`

```rust
use tower_http::services::ServeDir;

let app = Router::new()
    .nest_service("/static", ServeDir::new("public"));
```

`nest_service` nests any `Service<Request>` (not just a `Router`). This is how
you serve static files, mount a gRPC service, or proxy requests.

## Fallback handlers

```rust
let app = Router::new()
    .route("/known", get(handler))
    .fallback(handler_404);

async fn handler_404() -> (StatusCode, &'static str) {
    (StatusCode::NOT_FOUND, "Nothing here!")
}
```

The fallback catches any request that doesn't match a route. You can also set
fallbacks per nested router:

```rust
let user_routes = Router::new()
    .route("/{id}", get(get_user))
    .fallback(|| async { (StatusCode::NOT_FOUND, "User not found") });
```

## How `Router` implements `Service`

When a request arrives:

1. Axum looks up the path in the routing table (a `matchit` trie).
2. If matched, it extracts path parameters.
3. It calls the handler's `FromRequest` impl to build arguments.
4. It awaits the handler and converts the return value via `IntoResponse`.
5. If any step fails, it converts the rejection/error into a response.

The routing table is compiled at startup (not per-request). It's a prefix trie,
so lookup is `O(path_length)`, independent of the number of routes.

### Rejection handling

If a route matches but an extractor fails (e.g., `Path<u64>` but the parameter
is `"abc"`), Axum returns a **rejection**. By default, rejections become `400
Bad Request` or `422 Unprocessable Entity` with a text body.

You can customize this:

```rust
use axum::extract::rejection::PathRejection;

// Not directly; handling rejections requires converting Router into a Service
// and using handle_error. We'll cover this in Chapter 22.
```

## Route ordering

Routes are checked in the order they're registered. **More specific routes
should come before less specific ones:**

```rust
// Good: specific first
let app = Router::new()
    .route("/users/me", get(get_current_user))  // specific
    .route("/users/{id}", get(get_user));         // general

// Bad: general first — /users/me would match /users/{id} with id="me"
```

Axum uses a trie, so for most cases ordering doesn't matter (the trie finds the
most specific match). But for overlapping patterns like `/users/me` vs
`/users/{id}`, the trie correctly handles it regardless of order.

## `Router` as a `Service`

Since `Router` is a `Service`, you can use it programmatically:

```rust
use axum::Router;
use tower::ServiceExt;

#[tokio::test]
async fn test_app() {
    let app = Router::new()
        .route("/", get(|| async { "hello" }));

    let request = Request::builder()
        .uri("/")
        .body(axum::body::Body::empty())
        .unwrap();

    let response = app.oneshot(request).await.unwrap();
    assert_eq!(response.status(), StatusCode::OK);
}
```

This is the foundation of Axum testing (Chapter 25).

## Exercise 19.1: RESTful API skeleton

Build a RESTful API skeleton for a blog:
- `GET /posts` — list posts
- `GET /posts/{id}` — get one post
- `POST /posts` — create a post
- `PUT /posts/{id}` — update a post
- `DELETE /posts/{id}` — delete a post
- `GET /posts/{id}/comments` — list comments for a post
- `POST /posts/{id}/comments` — add a comment

Use nested routers for `/posts/{id}/comments`.

## Exercise 19.2: Static file serving

Create a router that:
1. Serves static files from `./public` at `/static`.
2. Has an API at `/api/health`.
3. Catches all other routes with a custom 404 page.

## Summary

- `.route(path, method(handler))` registers routes.
- `Path<T>` extracts path parameters (via `Deserialize` or `FromStr`).
- `nest` prefixes sub-routers; `merge` combines without prefix.
- `nest_service` mounts any `Service<Request>`.
- `fallback` catches unmatched routes.
- `Router` is a `Service` — test it with `oneshot`.

**Next: Chapter 20 —** Extractors: consuming the request. `State`, `Json`,
`Query`, `Headers`, and writing your own custom extractors.
