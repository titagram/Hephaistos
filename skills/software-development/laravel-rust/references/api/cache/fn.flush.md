> Laravel Rust 0.1.4 · `laravel::cache::flush` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.flush.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#579)

[laravel](../index.md)::[cache](index.md)

# Function flush 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#579)

``` rust
pub async fn flush() -> Result<(), Error>
```

Remove every value in the default store. See [`Repository::flush`](struct.Repository.md#method.flush "method laravel::cache::Repository::flush").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be written.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
