> Laravel Rust 0.1.4 · `laravel::cache::decrement` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.decrement.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#468)

[laravel](../index.md)::[cache](index.md)

# Function decrement 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#468)

``` rust
pub async fn decrement(key: &str, by: i64) -> Result<Option<i64>, Error>
```

Subtract `by` from an integer value in the default store. See [`Repository::decrement`](struct.Repository.md#method.decrement "method laravel::cache::Repository::decrement").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be written, when the value isn’t an integer, or on overflow.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
