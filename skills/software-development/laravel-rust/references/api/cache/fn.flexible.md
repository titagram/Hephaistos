> Laravel Rust 0.1.4 · `laravel::cache::flexible` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.flexible.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#528)

[laravel](../index.md)::[cache](index.md)

# Function flexible 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#528)

``` rust
pub async fn flexible<T, F, Fut>(
    key: &str,
    fresh: impl Into<ZonedDateTimeArithmetic>,
    stale: impl Into<ZonedDateTimeArithmetic>,
    callback: F,
) -> Result<T, Error>where
    T: Serialize + DeserializeOwned + Send + 'static,
    F: FnOnce() -> Fut + Send + 'static,
    Fut: Future<Output = Result<T, Error>> + Send + 'static,
```

The cached value of a key in the default store. A stale value is still returned while a background task refreshes it. See [`Repository::flexible`](struct.Repository.md#method.flexible "method laravel::cache::Repository::flexible").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be read or written, or with the callback’s error when it runs before returning.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
