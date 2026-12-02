> Laravel Rust 0.1.4 · `laravel::cache::lock` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.lock.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#552)

[laravel](../index.md)::[cache](index.md)

# Function lock 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#552)

``` rust
pub fn lock(
    name: &str,
    ttl: impl Into<ZonedDateTimeArithmetic>,
) -> Result<Lock, Error>
```

A lock in the default store, held for `ttl` once it’s taken. See [`Lock`](struct.Lock.md "struct laravel::cache::Lock").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default store isn’t defined, or when its configuration is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
