# Chapter 0 — Workspace Setup

Before we write a single line of async code, let's set up a workspace we'll use
across the entire book. Every example and exercise lives in a single Cargo
workspace, which means you only download dependencies once and everything
compiles together.

## Creating the workspace

```bash
cargo new zero-to-tokio --lib
cd zero-to-tokio
```

Replace the auto-generated `Cargo.toml` with a workspace manifest:

```toml
# Cargo.toml
[workspace]
resolver = "2"
members = [
    "chapters/*",
]

[workspace.dependencies]
tokio = { version = "1", features = ["full"] }
tokio-stream = "0.1"
tokio-util = "0.7"
tower = { version = "0.5", features = ["full"] }
tower-http = { version = "0.6", features = ["full"] }
axum = "0.8"
hyper = "1"
http = "1"
bytes = "1"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
anyhow = "1"
thiserror = "2"
tracing = "0.1"
tracing-subscriber = "0.3"
pin-project = "1"
async-stream = "0.3"
uuid = { version = "1", features = ["v4"] }
reqwest = { version = "0.12", features = ["json"] }

[workspace.package]
edition = "2021"
```

The `resolver = "2"` is required for workspaces using 2021 edition features
correctly. The `[workspace.dependencies]` table lets every crate member refer to
these versions without repeating them.

## Chapter crates structure

```
zero-to-tokio/
├── Cargo.toml          (workspace manifest)
├── chapters/
│   ├── ch01-futures/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       └── main.rs
│   ├── ch02-executors/
│   │   ├── Cargo.toml
│   │   └── src/
│   │       └── main.rs
│   └── ... (one crate per chapter that has code)
```

Each chapter crate's `Cargo.toml` looks like this:

```toml
# chapters/ch01-futures/Cargo.toml
[package]
name = "ch01-futures"
version.workspace = true
edition.workspace = true

[dependencies]
tokio.workspace = true
```

Using `.workspace = true` pulls the version from the workspace-level
`[workspace.dependencies]` and `[workspace.package]` tables.

> **Note:** Not every chapter has its own crate. Chapters that are purely
> explanatory (no code the reader needs to run) live only in the book text.
> But every chapter with exercises or runnable examples gets a crate.

## Running examples

All examples are standalone binaries:

```bash
cargo run --bin ch01-futures
```

Or, if a chapter has multiple binaries:

```bash
cargo run --bin ch04-echo-server
```

## The `full` feature

We're using `features = ["full"]` for Tokio throughout the book. This brings in
every Tokio feature—networking, filesystem, process management, signals, I/O
utilities, time, synchronization primitives, and the multi-threaded runtime.

In production you'd slim this down to only what you need (see Appendix B), but
for learning it's one less thing to configure.

## The companion repository

Every code listing in this book comes from a real, compilable source file in
the companion repository at `https://github.com/get-to-tokio/get-to-tokio`. If
a code snippet isn't working for you, the repository has the canonical version.

Now, with our workspace ready, let's understand what async Rust actually _is_.
