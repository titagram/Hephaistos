> Laravel Rust 0.1.4 · `laravel::task::sleep` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/fn.sleep.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#153)

[laravel](../index.md)::[task](index.md)

# Function sleep 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#153)

``` rust
pub fn sleep(
    span: impl Into<ZonedDateTimeArithmetic>,
) -> impl Future<Output = ()> + Send + Sync + 'static
```

Waits for `span`, such as `500.milliseconds()`, without blocking the thread.

Other requests and tasks keep running while the caller waits. The wait starts when you call `sleep`.

``` rust
use laravel::task;
use laravel::time::ToSpan;

task::sleep(500.milliseconds()).await;
```
