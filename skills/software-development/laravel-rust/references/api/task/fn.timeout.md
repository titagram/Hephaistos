> Laravel Rust 0.1.4 · `laravel::task::timeout` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/fn.timeout.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#130)

[laravel](../index.md)::[task](index.md)

# Function timeout 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#130)

``` rust
pub fn timeout<F>(
    limit: impl Into<ZonedDateTimeArithmetic>,
    future: F,
) -> impl Future<Output = Result<<F as IntoFuture>::Output, Error>>where
    F: IntoFuture,
```

Runs `future` with a time limit, such as `3.seconds()`, and returns its output.

`future` may be anything you can `.await`, such as a request builder. The limit starts when you call `timeout`. If the future doesn’t finish in time, `timeout` drops it, which cancels the work at the `.await` it was waiting on.

`timeout` wraps the output in a `Result`, so a fallible future needs two `?`. The first `?` handles the time limit, and the second handles the future’s own error.

``` rust
use laravel::http::client;
use laravel::task;
use laravel::time::ToSpan;

let response = task::timeout(3.seconds(), client::get("https://rates.example.com/latest")).await??;
```

<a id="errors"></a>

## [§](#errors)Errors

Fails with [`TimedOut`](struct.TimedOut.md "struct laravel::task::TimedOut"), a `504 Gateway Timeout` error, when the future doesn’t finish within the limit.
