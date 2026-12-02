> Laravel Rust 0.1.4 · `laravel::cache::has` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.has.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#360)

[laravel](../index.md)::[cache](index.md)

# Function has 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#360)

``` rust
pub async fn has(key: &str) -> Result<bool, Error>
```

Whether a key has a value in the default store. See [`Repository::has`](struct.Repository.md#method.has "method laravel::cache::Repository::has").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be read.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
