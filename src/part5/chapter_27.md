# Chapter 27 — Authentication with JWT

Most APIs need authentication. We'll implement JWT-based auth with middleware,
a custom extractor for the authenticated user, token refresh, and role-based
authorization.

## How it works

```
Client                          Server
  |                               |
  |-- POST /auth/login ---------->|
  |   { username, password }      |
  |<-- { access_token, refresh } -|
  |                               |
  |-- GET /todos ---------------->|
  |   Authorization: Bearer <jwt> |
  |<-- [todos...] ---------------|
```

1. Client sends credentials to `/auth/login`.
2. Server returns an **access token** (short-lived, e.g., 15 minutes) and a
   **refresh token** (long-lived, e.g., 7 days).
3. Client includes the access token in the `Authorization: Bearer <token>`
   header for subsequent requests.
4. When the access token expires, the client calls `/auth/refresh` with the
   refresh token to get a new access token.

## Dependencies

```toml
[dependencies]
jsonwebtoken = "9"
argon2 = "0.5"  # password hashing
chrono = { version = "0.4", features = ["serde"] }
```

## JWT claims

```rust
use serde::{Deserialize, Serialize};
use chrono::{Utc, Duration};

#[derive(Debug, Serialize, Deserialize)]
pub struct Claims {
    pub sub: String,      // subject (user ID)
    pub role: String,     // user role
    pub exp: usize,       // expiration timestamp
    pub iat: usize,       // issued at
}

impl Claims {
    pub fn new(user_id: String, role: String, ttl_minutes: i64) -> Self {
        let now = Utc::now();
        Claims {
            sub: user_id,
            role,
            iat: now.timestamp() as usize,
            exp: (now + Duration::minutes(ttl_minutes)).timestamp() as usize,
        }
    }
}
```

## JWT encoding and decoding

```rust
use jsonwebtoken::{encode, decode, Header, Validation, EncodingKey, DecodingKey, Algorithm};

pub struct JwtConfig {
    pub secret: String,
    pub access_ttl_minutes: i64,
    pub refresh_ttl_days: i64,
}

pub fn create_access_token(user_id: &str, role: &str, config: &JwtConfig) -> Result<String, AppError> {
    let claims = Claims::new(
        user_id.to_string(),
        role.to_string(),
        config.access_ttl_minutes,
    );
    encode(
        &Header::default(),
        &claims,
        &EncodingKey::from_secret(config.secret.as_bytes()),
    )
    .map_err(|e| AppError::Internal(e.into()))
}

pub fn create_refresh_token(user_id: &str, config: &JwtConfig) -> Result<String, AppError> {
    let claims = Claims::new(
        user_id.to_string(),
        "refresh".into(),
        config.refresh_ttl_days * 24 * 60,
    );
    encode(
        &Header::default(),
        &claims,
        &EncodingKey::from_secret(config.secret.as_bytes()),
    )
    .map_err(|e| AppError::Internal(e.into()))
}

pub fn verify_token(token: &str, config: &JwtConfig) -> Result<Claims, AppError> {
    decode::<Claims>(
        token,
        &DecodingKey::from_secret(config.secret.as_bytes()),
        &Validation::new(Algorithm::HS256),
    )
    .map(|data| data.claims)
    .map_err(|e| AppError::Unauthorized(format!("Invalid token: {e}")))
}
```

## The `AuthUser` extractor

This is the heart of the auth system—a custom extractor that validates the JWT
and returns the authenticated user:

```rust
use axum::{
    extract::FromRequestParts,
    http::{request::Parts, StatusCode},
    async_trait,
};
use axum::http::header::AUTHORIZATION;

#[derive(Debug, Clone)]
pub struct AuthUser {
    pub user_id: String,
    pub role: String,
}

#[async_trait]
impl<S> FromRequestParts<S> for AuthUser
where
    S: Send + Sync,
{
    type Rejection = (StatusCode, &'static str);

    async fn from_request_parts(parts: &mut Parts, _state: &S) -> Result<Self, Self::Rejection> {
        // Get the JWT config from extensions (injected by middleware)
        let config = parts.extensions
            .get::<JwtConfig>()
            .ok_or((StatusCode::INTERNAL_SERVER_ERROR, "Missing JWT config"))?;

        // Get the Authorization header
        let auth_header = parts.headers
            .get(AUTHORIZATION)
            .and_then(|v| v.to_str().ok())
            .ok_or((StatusCode::UNAUTHORIZED, "Missing Authorization header"))?;

        // Parse "Bearer <token>"
        let token = auth_header
            .strip_prefix("Bearer ")
            .ok_or((StatusCode::UNAUTHORIZED, "Invalid Authorization format"))?;

        // Verify token
        let claims = verify_token(token, config)
            .map_err(|_| (StatusCode::UNAUTHORIZED, "Invalid or expired token"))?;

        Ok(AuthUser {
            user_id: claims.sub,
            role: claims.role,
        })
    }
}
```

Now handlers can use `AuthUser`:

```rust
async fn get_profile(auth: AuthUser) -> impl IntoResponse {
    Json(json!({
        "user_id": auth.user_id,
        "role": auth.role,
    }))
}
```

Just by adding `AuthUser` as a parameter, the handler is protected. No
middleware needed—the extractor does the work.

## Injecting JWT config

The `AuthUser` extractor expects `JwtConfig` in the request extensions. We need
a middleware to inject it:

```rust
use axum::middleware;
use axum::http::Request;
use axum::body::Body;
use std::sync::Arc;

async fn inject_jwt_config(
    mut request: Request<Body>,
    next: middleware::Next,
) -> Response {
    // Get config from State or from a global
    let config = /* ... */;
    request.extensions_mut().insert(config);
    next.run(request).await
}
```

Alternatively, use `FromRef` + `State`:

```rust
#[async_trait]
impl<S> FromRequestParts<S> for AuthUser
where
    JwtConfig: FromRef<S>,
    S: Send + Sync,
{
    type Rejection = (StatusCode, &'static str);

    async fn from_request_parts(parts: &mut Parts, state: &S) -> Result<Self, Self::Rejection> {
        let config = JwtConfig::from_ref(state);
        // ... rest is the same
    }
}
```

This way, `AuthUser` gets the config from the application state directly, no
middleware needed.

## Login and refresh handlers

```rust
use axum::{Json, extract::State};

#[derive(Deserialize)]
pub struct LoginRequest {
    pub username: String,
    pub password: String,
}

#[derive(Serialize)]
pub struct TokenResponse {
    pub access_token: String,
    pub refresh_token: String,
    pub token_type: String,  // "bearer"
    pub expires_in: i64,
}

async fn login(
    State(state): State<AppState>,
    Json(req): Json<LoginRequest>,
) -> Result<Json<TokenResponse>, AppError> {
    // Verify credentials (check against database)
    let user = state.db.verify_user(&req.username, &req.password).await?;

    let access = create_access_token(&user.id, &user.role, &state.jwt_config)?;
    let refresh = create_refresh_token(&user.id, &state.jwt_config)?;

    Ok(Json(TokenResponse {
        access_token: access,
        refresh_token: refresh,
        token_type: "bearer".into(),
        expires_in: state.jwt_config.access_ttl_minutes * 60,
    }))
}

#[derive(Deserialize)]
pub struct RefreshRequest {
    pub refresh_token: String,
}

async fn refresh(
    State(state): State<AppState>,
    Json(req): Json<RefreshRequest>,
) -> Result<Json<TokenResponse>, AppError> {
    // Verify the refresh token
    let claims = verify_token(&req.refresh_token, &state.jwt_config)?;

    // Check that the user still exists and is allowed to refresh
    let user = state.db.get_user(&claims.sub).await?;

    let access = create_access_token(&user.id, &user.role, &state.jwt_config)?;
    let refresh = create_refresh_token(&user.id, &state.jwt_config)?;

    Ok(Json(TokenResponse {
        access_token: access,
        refresh_token: refresh,
        token_type: "bearer".into(),
        expires_in: state.jwt_config.access_ttl_minutes * 60,
    }))
}
```

## Role-based authorization

For endpoints that require a specific role, create a wrapper extractor:

```rust
#[derive(Debug, Clone)]
pub struct AdminUser(pub AuthUser);

#[async_trait]
impl<S> FromRequestParts<S> for AdminUser
where
    AuthUser: FromRequestParts<S>,
    S: Send + Sync,
{
    type Rejection = (StatusCode, &'static str);

    async fn from_request_parts(parts: &mut Parts, state: &S) -> Result<Self, Self::Rejection> {
        let user = AuthUser::from_request_parts(parts, state).await?;
        if user.role != "admin" {
            return Err((StatusCode::FORBIDDEN, "Admin access required"));
        }
        Ok(AdminUser(user))
    }
}
```

```rust
async fn admin_dashboard(_admin: AdminUser) -> impl IntoResponse {
    "Welcome, admin!"
}
```

## Complete auth router

```rust
pub fn auth_routes<S>(state: S) -> Router<S>
where
    S: Clone + Send + Sync + 'static,
    AppState: FromRef<S>,
{
    Router::new()
        .route("/login", post(login))
        .route("/refresh", post(refresh))
        .with_state(state)
}

pub fn protected_routes<S>(state: S) -> Router<S>
where
    S: Clone + Send + Sync + 'static,
    AppState: FromRef<S>,
{
    Router::new()
        .route("/todos", get(list_todos).post(create_todo))
        .route("/todos/{id}", get(get_todo).put(update_todo).delete(delete_todo))
        .route("/admin", get(admin_dashboard))
        .with_state(state)
}

// Main router
let app = Router::new()
    .nest("/auth", auth_routes(state.clone()))
    .nest("/api", protected_routes(state.clone()));
```

## Security considerations

- **Use `HS256` only for internal services.** For public APIs, use `RS256`
  (asymmetric): the auth server signs with a private key, services verify with
  a public key.
- **Store secrets in environment variables**, never in source code.
- **Rotate signing keys** periodically; support multiple valid keys during
  rotation.
- **Set short access token lifetimes** (5–15 minutes) and longer refresh
  lifetimes (7–30 days).
- **Blacklist revoked refresh tokens** in a database or cache (Redis).
- **Use `argon2` for password hashing**, not `bcrypt` or `sha256`.
- **Rate-limit login endpoints** to prevent brute-force attacks.

## Exercise 27.1: Implement JWT auth

1. Implement the `AuthUser` extractor with `FromRequestParts`.
2. Add login, refresh, and a protected endpoint.
3. Write tests: test login succeeds, test login fails with wrong password,
   test protected endpoint with valid token, test protected endpoint with
   invalid token, test admin endpoint with non-admin role.

## Exercise 27.2: Token blacklisting

1. Add a `token_blacklist` table (or Redis set) for revoked refresh tokens.
2. On logout, add the refresh token to the blacklist.
3. In the refresh handler, check the blacklist.
4. Implement a cleanup task that removes expired tokens from the blacklist.

## Summary

- `FromRequestParts` for the `AuthUser` extractor validates JWT from headers.
- JWT config can come from state (`FromRef`) or request extensions.
- Role-based auth: create wrapper extractors that check claims.
- Split public routes (`/auth`) and protected routes (`/api`) into separate
  routers.
- Short-lived access tokens + long-lived refresh tokens is the standard
  pattern.
- Use `RS256` for public APIs; always rotate keys; rate-limit login.

**Next: Chapter 28 —** The reverse proxy: forwarding requests, handling
WebSocket upgrades, and production considerations.
