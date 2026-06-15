# Appendix C — Further Reading

## Official resources

- **[Tokio Tutorial](https://tokio.rs/tokio/tutorial)** — The official Tokio
  tutorial. Covers the runtime, I/O, channels, and more. A good companion to
  Part II of this book.

- **[Tokio API Docs](https://docs.rs/tokio)** — Comprehensive and
  well-organized. The module-level docs are especially good.

- **[Tower Guides](https://github.com/tower-rs/tower/tree/master/guides)** —
  Official Tower guides, including "Building a Middleware from Scratch." The
  inspiration for Chapters 13–15.

- **[Axum Docs](https://docs.rs/axum)** — The Axum crate documentation. The
  examples directory in the repo is a goldmine.

- **[Axum Examples](https://github.com/tokio-rs/axum/tree/main/examples)** —
  Official examples: todos, JWT, reverse proxy, SSE, WebSockets, templates,
  graceful shutdown, and more.

## Deep dives

- **[Asynchronous Programming in Rust](https://rust-lang.github.io/async-book/)** —
  The "brown book." The official Rust async book. Covers `Future`, `Pin`,
  executors, and async/await from the language perspective.

- **["The Why, What, and How of Pinning in Rust"](https://www.youtube.com/watch?v=DkMwYxfSYNQ)** —
  Jon Gjengset's video (and accompanying blog post). The definitive deep dive
  on `Pin`. Watch it after Chapter 3.

- **["Pin and Suffering"](https://fasterthanli.me/articles/pin-and-suffering)** —
  Fasterthanlime's series on `Pin`. Detailed and opinionated.

- **["Inventing the Service trait"](https://tokio.rs/blog/2021-05-14-inventing-the-service-trait)** —
  Tokio blog post by David Pedersen. The origin story of Tower's design.
  Essential reading after Chapter 13.

- **["Building a Middleware from Scratch"](https://github.com/tower-rs/tower/blob/master/guides/building-a-middleware-from-scratch.md)** —
  Official Tower guide. Walkthrough of building a timeout middleware with
  `pin-project`.

## Books

- **"Rust for Rustaceans"** by Jon Gjengset — Chapter on async Rust. Covers
  `Pin`, `Waker`, executors, and advanced patterns. Intermediate-to-advanced.

- **"Zero to Production in Rust"** by Luca Palmieri — A complete walkthrough of
  building a production email newsletter service with Actix (and later Axum).
  Covers testing, deployment, observability. Complementary to this book's Part
  V.

## Talks

- **["The State of Async Rust"](https://www.youtube.com/watch?v=ThjvMReO8Oc)** —
  Tokio team members discuss the current state and future of async Rust.

- **["What's New in Axum"](https://www.youtube.com/results?search_query=axum+rust+talk)** —
  Various talks by David Pedersen on Axum design and new features.

## Community

- **[Tokio Discord](https://discord.gg/tokio)** — The `#tokio-users` and
  `#axum` channels are active and welcoming.

- **[Rust Community Discord](https://discord.gg/rust-lang)** — The `#async`
  channel.

- **[Users Forum](https://users.rust-lang.org/)** — Tag questions with `tokio`,
  `tower`, or `axum`.

## Staying current

- **[This Week in Rust](https://this-week-in-rust.org/)** — Weekly newsletter.
  Covers async Rust developments.

- **[Tokio Blog](https://tokio.rs/blog)** — Announcements, deep dives, and
  roadmap updates.

- **[Axum Changelog](https://github.com/tokio-rs/axum/blob/main/CHANGELOG.md)** —
  Breaking changes and new features.

- **[Tower Changelog](https://github.com/tower-rs/tower/blob/master/tower/CHANGELOG.md)** —
  Middleware changes.

## Related projects worth knowing

- **[`tonic`](https://github.com/hyperium/tonic)** — gRPC framework built on
  Tower and Tokio. Uses the same `Service` abstraction.

- **[`rama`](https://github.com/plabayo/rama)** — Proxy framework built on
  Tower and Tokio. Useful for building custom proxies and API gateways.

- **[`sqlx`](https://github.com/launchbadge/sqlx)** — Async SQL toolkit.
  Compile-time checked queries for Postgres, MySQL, SQLite.

- **[`reqwest`](https://github.com/seanmonstar/reqwest)** — HTTP client built on
  Tokio and `hyper`. The standard choice for calling HTTP APIs from async Rust.

- **[`tracing`](https://github.com/tokio-rs/tracing)** — Structured logging
  framework. Integrates deeply with Tokio and Tower.

## Glossary

- **Future** — A value that may not be ready yet. Poll it to find out.
- **Executor** — The loop that polls futures. Tokio is an executor.
- **Task** — A top-level future spawned on the executor.
- **Waker** — A handle that tells the executor to poll a task again.
- **Pin** — Prevents a value from being moved in memory.
- **Stream** — An async iterator. Produces multiple values over time.
- **Service** — Tower's request/response abstraction. Has `poll_ready` and
  `call`.
- **Layer** — Tower's middleware factory. Wraps a service with additional
  behavior.
- **Extractor** — Axum's mechanism for consuming request data. Implements
  `FromRequest`.
- **Middleware** — Code that runs before/after a handler. In Axum, it's a
  Tower `Layer`.
- **State** — Application-wide data accessible to handlers via `State<T>`.
- **Backpressure** — Slowing down producers when consumers can't keep up.
- **CancellationToken** — A mechanism for signalling graceful shutdown.
