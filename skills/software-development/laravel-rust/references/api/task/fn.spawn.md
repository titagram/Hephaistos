> Laravel Rust 0.1.4 · `laravel::task::spawn` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/fn.spawn.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#204)

[laravel](../index.md)::[task](index.md)

# Function spawn 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#204)

``` rust
pub fn spawn<F>(future: F) -> JoinHandle<<F as Future>::Output> ⓘwhere
    F: Future + Send + 'static,
    <F as Future>::Output: Send + 'static,
```

Spawns an async task with the caller’s context and tracing span.

Returns Tokio’s [`JoinHandle`](https://docs.rs/tokio/1.53.2/x86_64-unknown-linux-gnu/tokio/runtime/task/join/struct.JoinHandle.html "struct tokio::runtime::task::join::JoinHandle"), which resolves to the task’s output.

The task shares the caller’s context, including its values and `once` memos, rather than copying it. Errors and unwind panics come back through the handle, and nothing reports them. Dropping the handle detaches the task but doesn’t cancel it. The server’s graceful shutdown doesn’t wait for the task, so use [`background`](fn.background.md "fn laravel::task::background") for fire-and-forget work that shutdown waits for.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context, and without a Tokio runtime.

``` rust
async fn example() -> laravel::Result<String> {
    let handle = laravel::task::spawn(async { laravel::url::to("/users") });

    Ok(handle.await?)
}
```
