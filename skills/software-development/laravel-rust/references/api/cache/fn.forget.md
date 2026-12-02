> Laravel Rust 0.1.4 · `laravel::cache::forget` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.forget.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#481)

[laravel](../index.md)::[cache](index.md)

# Function forget 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#481)

``` rust
pub async fn forget(key: &str) -> Result<bool, Error>
```

Remove a key from the default store. See [`Repository::forget`](struct.Repository.md#method.forget "method laravel::cache::Repository::forget").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be written.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
