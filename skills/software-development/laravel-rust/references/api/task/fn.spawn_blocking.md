> Laravel Rust 0.1.4 · `laravel::task::spawn_blocking` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/fn.spawn_blocking.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#236)

[laravel](../index.md)::[task](index.md)

# Function spawn_blocking 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#236)

``` rust
pub fn spawn_blocking<F, T>(function: F) -> JoinHandle<T> ⓘwhere
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
```

Runs a synchronous closure on Tokio’s blocking pool, with the caller’s context and tracing span.

Returns Tokio’s [`JoinHandle`](https://docs.rs/tokio/1.53.2/x86_64-unknown-linux-gnu/tokio/runtime/task/join/struct.JoinHandle.html "struct tokio::runtime::task::join::JoinHandle"), which resolves to the closure’s return value.

The closure shares the caller’s context, and unwind panics come back through the handle. Once the closure starts, nothing can abort it, even if the caller times out or drops the handle. For CPU-heavy work, limit how many closures run at once. For ordinary async I/O, use an async task instead. Server shutdown doesn’t wait for this work.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context, and without a Tokio runtime.

``` rust
async fn example() -> laravel::Result<String> {
    let name = laravel::task::spawn_blocking(|| laravel::config().app.name.clone()).await?;

    Ok(name)
}
```
