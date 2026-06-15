# Preface

Welcome! If you're holding this book, you probably know Rust well enough to
write structs, match enums, wrangle lifetimes, and argue about `?` vs `.unwrap()`.
But async Rust? That's a different beast. You've heard the words—`Future`,
`Pin`, `poll`, `tokio::spawn`—and they sound vaguely intimidating.

This book takes you from "I've never written an `async fn`" to "I can build a
production-ready web service with Axum *and* I understand what's happening
under the hood." We'll go deep, but we'll go step by step.

## Who this book is for

- You're comfortable with Rust's core: ownership, borrowing, lifetimes, traits,
  generics, error handling, closures.
- You've built at least one non-trivial synchronous Rust program.
- You've never written async Rust—or you've copy-pasted `#[tokio::main]` a few
  times without really knowing what it does.
- You want to understand the *why*, not just the *how*.

## Who this book is NOT for

- Absolute Rust beginners. If `Arc<Mutex<T>>` still feels mysterious, spend a
  few more weeks with the standard library first, then come back.
- Experts who already know the internals of `Pin` and have written their own
  Tower middleware. This book will bore you.

## What we'll build

Throughout the book you'll write:

- A tiny async runtime (yes, really—Chapter 2)
- An echo server, a key-value store, a Redis client
- Your own Tower middleware from scratch
- A REST API with Axum: todos, authentication, file uploads
- A reverse proxy

Every piece of code in this book compiles. Every example has been tested
against Tokio 1.x, Tower 0.5, and Axum 0.8—the latest stable releases as of
writing.

## How to read this book

The book is meant to be read **in order**, especially Parts I through IV. Each
chapter builds on concepts from the previous ones. If you jump straight to
"Hello Axum" in Chapter 18, you'll miss the foundation that makes the framework
make sense.

Part V consists of longer worked examples you can read in any order, though
they assume you've absorbed Parts I–IV.

## The Tokio ecosystem map

Before we dive in, here's the lay of the land:

```
┌─────────────────────────────────────────┐
│ Your Application                        │
├─────────────────────────────────────────┤
│ axum          (web framework)           │
├───────────────┬─────────────────────────┤
│ tower-http    │ tower (service layer)   │
├───────────────┴─────────────────────────┤
│ hyper         (HTTP implementation)     │
├─────────────────────────────────────────┤
│ tokio         (async runtime)           │
├─────────────────────────────────────────┤
│ mio           (OS event loop)           │
└─────────────────────────────────────────┘
```

- **Tokio** is the foundation—the async runtime that schedules tasks, manages
  I/O, and provides channels/timers/synchronization primitives.
- **Tower** is the middleware layer. It defines the `Service` trait, which is
  how every component—from a timeout wrapper to a load balancer—exposes a
  uniform request/response interface.
- **Tower-HTTP** is a set of HTTP-specific Tower middleware: CORS, compression,
  tracing, request limiting.
- **Axum** is the web framework. It builds on Tower, using `Service` as its
  core abstraction. Routes, extractors, and responses all compose through Tower.
- **Hyper** is the low-level HTTP library that Axum (and every other Rust HTTP
  framework) sits on top of.

The beauty of this stack: Tower middleware works everywhere. Write a timeout
layer once, use it in your Axum app, your gRPC service, and your custom TCP
server. We'll exploit this throughout the book.

## Conventions

- `//> ` indicates program output
- References to the *standard library* mean `std`; references to Tokio's
  synchronization primitives use fully qualified paths like `tokio::sync::Mutex`
- We use 2021 edition Rust throughout

## A note on async Rust's reputation

Async Rust has a reputation for being hard. Some of that is earned—`Pin` is
genuinely tricky, and the compiler error messages can be inscrutable. But a lot
of the difficulty comes from not having a mental model for what's happening.
Once you understand that a `Future` is just a state machine, that `.await` is
just a function call that might return `Pending`, and that the executor is just
a loop polling futures—the rest follows.

By the end of Chapter 3, you'll have that mental model. Everything after that
is application.

Let's get started.
