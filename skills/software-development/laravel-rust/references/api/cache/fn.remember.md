> Laravel Rust 0.1.4 · `laravel::cache::remember` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.remember.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#508)

[laravel](../index.md)::[cache](index.md)

# Function remember 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#508)

``` rust
pub async fn remember<T, F, Fut>(
    key: &str,
    ttl: impl Into<ZonedDateTimeArithmetic>,
    callback: F,
) -> Result<T, Error>where
    T: Serialize + DeserializeOwned,
    F: FnOnce() -> Fut,
    Fut: Future<Output = Result<T, Error>>,
```

The cached value of a key in the default store, or else the callback’s value, which is then cached. See [`Repository::remember`](struct.Repository.md#method.remember "method laravel::cache::Repository::remember").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be read or written, or with the callback’s error.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
