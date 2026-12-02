> Laravel Rust 0.1.4 · `laravel::task::map` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/fn.map.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#61)

[laravel](../index.md)::[task](index.md)

# Function map 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task.rs#61)

``` rust
pub fn map<I, T, R, E, F, Fut>(
    items: I,
    limit: usize,
    operation: F,
) -> impl Future<Output = Result<Vec<R>, E>>where
    I: IntoIterator<Item = T>,
    F: FnMut(T) -> Fut,
    Fut: Future<Output = Result<R, E>>,
```

Runs `operation` for each item in `items`, with at most `limit` operations in flight at once, and returns their results in the order of `items`.

The operations run concurrently within the calling task, so `operation` may borrow local variables and shares the caller’s application context and tracing span. As soon as one operation finishes, the next item starts.

If an operation returns `Err`, `map` stops starting new items, drops the other in-flight futures to cancel them, and returns that error.

``` rust
use laravel::http::client;
use laravel::task;
use serde_json::Value;

let orgs = ["laravel", "rust-lang", "tokio-rs"];

let profiles = task::map(orgs, 5, async |org| {
    client::get("https://api.github.com/orgs/{org}")
        .url_parameters([("org", org)])
        .await?
        .json::<Value>()
})
.await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns the first error returned by `operation`.

<a id="panics"></a>

## [§](#panics)Panics

Panics if `limit` is `0`.
