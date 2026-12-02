> Laravel Rust 0.1.4 · `laravel::cache::increment` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.increment.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#441)

[laravel](../index.md)::[cache](index.md)

# Function increment 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#441)

``` rust
pub async fn increment(key: &str, by: i64) -> Result<Option<i64>, Error>
```

Add `by` to an integer value in the default store. See [`Repository::increment`](struct.Repository.md#method.increment "method laravel::cache::Repository::increment").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be written, when the value isn’t an integer, or on overflow.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
