> Laravel Rust 0.1.4 · `laravel::cache::restore_lock` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.restore_lock.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#566)

[laravel](../index.md)::[cache](index.md)

# Function restore_lock 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#566)

``` rust
pub fn restore_lock(name: &str, owner: &str) -> Result<Lock, Error>
```

A lock in the default store that `owner` holds. See [`Repository::restore_lock`](struct.Repository.md#method.restore_lock "method laravel::cache::Repository::restore_lock").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default store isn’t defined, or when its configuration is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
