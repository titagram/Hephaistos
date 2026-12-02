> Laravel Rust 0.1.4 · `laravel::cache::pull` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.pull.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#386)

[laravel](../index.md)::[cache](index.md)

# Function pull 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#386)

``` rust
pub async fn pull<T>(key: &str) -> Result<Option<T>, Error>where
    T: DeserializeOwned,
```

Remove a key from the default store and return the value it had. See [`Repository::pull`](struct.Repository.md#method.pull "method laravel::cache::Repository::pull").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be read or written, or when the value can’t be read as a `T`.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
