> Laravel Rust 0.1.4 · `laravel::cache::memo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.memo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#334)

[laravel](../index.md)::[cache](index.md)

# Function memo 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#334)

``` rust
pub fn memo() -> Result<Repository, Error>
```

The default store with a memo, which remembers the values it reads for the rest of the request. See [`Repository::memo`](struct.Repository.md#method.memo "method laravel::cache::Repository::memo").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default store isn’t defined, or when its configuration is invalid.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
