# Chapter 23 — Application State

Every real server has shared state: database pools, configuration, caches,
metrics. Axum makes shared state type-safe through the `State<S>` extractor.

## `Router::with_state`

```rust
use std::sync::Arc;
use axum::extract::State;

#[derive(Clone)]
struct AppState {
    db: sqlx::PgPool,
    config: Arc<Config>,
    cache: redis::aio::ConnectionManager,
}

let state = AppState {
    db: pool,
    config: Arc::new(config),
    cache: redis_client,
};

let app = Router::new()
    .route("/", get(home))
    .with_state(state);
```

The router is now `Router<AppState>` instead of `Router<()>`. Only handlers
that use `State<AppState>` are affected—handlers without `State` still work.

## Using `State<S>` in handlers

```rust
async fn home(State(state): State<AppState>) -> impl IntoResponse {
    let row: (i64,) = sqlx::query_as("SELECT COUNT(*) FROM users")
        .fetch_one(&state.db)
        .await
        .unwrap();
    format!("{} users", row.0)
}
```

The state type parameter must match the router's state type. If you try to use
`State<OtherType>` when the router has `Router<AppState>`, you get a compile
error.

### Type mismatch errors

```
error[E0277]: the trait bound `fn(State<OtherType>) -> ... {handler}:
    Handler<_, AppState>` is not satisfied
```

This means your handler expects `State<OtherType>` but the router has
`AppState`. Fix: use `State<AppState>` or change the router's state type.

## `FromRef` — substate extraction

Sometimes a handler only needs part of the state. `FromRef` lets you extract
subsets:

```rust
use axum::extract::FromRef;

#[derive(Clone)]
struct AppState {
    db: sqlx::PgPool,
    cache: redis::aio::ConnectionManager,
}

impl FromRef<AppState> for sqlx::PgPool {
    fn from_ref(state: &AppState) -> Self {
        state.db.clone()
    }
}

impl FromRef<AppState> for redis::aio::ConnectionManager {
    fn from_ref(state: &AppState) -> Self {
        state.cache.clone()
    }
}
```

Now handlers can request just what they need:

```rust
async fn get_user(State(pool): State<sqlx::PgPool>) -> impl IntoResponse { }
async fn get_cache(State(cache): State<redis::aio::ConnectionManager>) -> impl IntoResponse { }
```

Both work with the same `Router<AppState>`. `FromRef` is automatically
implemented for types that implement `Clone` and are fields of the state
struct (via `#[derive(FromRef)]` from `axum-extra` or manual impl).

> **Important:** The `State` extractor uses reference counting; implementing
> `FromRef` doesn't allocate—it just calls `clone()` on the field. Make sure
> your state fields are cheap to clone (use `Arc`, or ensure the type itself is
> cheap).

## The `Arc<AppState>` pattern

```rust
use std::sync::Arc;

#[derive(Clone)]
struct AppStateInner {
    db: sqlx::PgPool,
    config: Config,
}

type AppState = Arc<AppStateInner>;

let state: AppState = Arc::new(AppStateInner {
    db: pool,
    config,
});

let app = Router::new()
    .route("/", get(home))
    .with_state(state);
```

`Arc<AppStateInner>` is cheap to clone (just increments a reference count).
This is the most common pattern in production.

## State vs Extensions

| Feature | `State<S>` | `Extension<T>` |
|---------|-----------|----------------|
| Type safety | Compile-time (mismatch = compile error) | Runtime (missing = runtime error) |
| Multiple values | One state type | Many extensions of different types |
| Set by | `Router::with_state()` | Middleware (`AddExtensionLayer`) |
| Use case | Application-wide data | Per-request metadata |
| Missing handler | Compile error | `500 Internal Server Error` or custom |

**Use `State` for application-wide shared data** (database pools, config,
caches). **Use `Extension` for per-request data** set by middleware (trace IDs,
user info).

## Passing state to nested routers

```rust
let user_routes = Router::new()
    .route("/", get(list_users));

let app = Router::new()
    .nest("/users", user_routes)
    .with_state(my_state);
```

The state flows to nested routers automatically. All nested routers inherit the
parent's state type.

If a nested router needs a *different* state type:

```rust
let user_routes = Router::new()
    .route("/", get(list_users))
    .with_state(user_state);  // Router<UserState>

let app = Router::new()
    .route("/health", get(health))
    .with_state(app_state);   // Router<AppState>

// Can't directly nest: state types differ.
// Use nest_service instead:
app.nest_service("/users", user_routes);
```

`nest_service` doesn't propagate state—it just forwards requests.

## State initialization patterns

### Lazy initialization with `OnceLock`

```rust
use std::sync::OnceLock;
static CONFIG: OnceLock<Config> = OnceLock::new();

fn config() -> &'static Config {
    CONFIG.get_or_init(|| Config::load())
}
```

### Async initialization before building the router

```rust
#[tokio::main]
async fn main() {
    let pool = sqlx::PgPool::connect(&config.database_url).await.unwrap();
    let redis = redis::Client::open(config.redis_url).unwrap();

    let state = AppState { db: pool, cache: redis };

    let app = Router::new()
        .route("/", get(home))
        .with_state(state);

    let listener = TcpListener::bind("127.0.0.1:3000").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}
```

### State with `ServiceBuilder`

You can also inject state via Tower layers:

```rust
use tower_http::add_extension::AddExtensionLayer;

let app = Router::new()
    .route("/", get(home))
    .layer(AddExtensionLayer::new(my_state));
```

Then extract with `Extension<MyState>` instead of `State<MyState>`. The Tower
approach is more flexible (multiple extension types) but less type-safe.

## Exercise 23.1: Multi-tenant state

Build an app where:
1. State contains a `HashMap<String, TenantConfig>` keyed by tenant ID.
2. A middleware extracts the tenant from a subdomain or header.
3. Handlers receive `State<TenantConfig>` for the current tenant.
4. Missing tenant returns `404`.

Hint: Use `FromRef` on a custom state wrapper or use `Extension` injected by
middleware.

## Exercise 23.2: Sharded state

Implement a sharded counter as application state:
1. State contains `Vec<Arc<Mutex<u64>>>` (N shards).
2. Handlers receive `State<Vec<Arc<Mutex<u64>>>>` and increment a random shard.
3. A `/count` endpoint sums all shards.
4. Prefer `std::sync::Mutex` (remember the rule: drop guard before `.await`).

## Summary

- `Router::with_state(s)` parameterizes the router with a state type.
- `State<S>` extractor gives handlers access to state.
- `FromRef` lets handlers request substate (implementation is just cloning).
- `Arc<AppState>` is the standard pattern for cheap cloning.
- `State` is compile-time typed; `Extension` is runtime typed.
- Nested routers inherit parent state.

**Next: Chapter 24 —** Middleware in Axum: `middleware::from_fn`, route-layer,
and how Axum composes with Tower layers.
