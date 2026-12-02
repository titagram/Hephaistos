> Laravel Rust 0.1.4 · `laravel::cache::touch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/fn.touch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#494)

[laravel](../index.md)::[cache](index.md)

# Function touch 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/cache.rs#494)

``` rust
pub async fn touch(
    key: &str,
    ttl: impl Into<ZonedDateTimeArithmetic>,
) -> Result<bool, Error>
```

Give a value in the default store a new lifetime. See [`Repository::touch`](struct.Repository.md#method.touch "method laravel::cache::Repository::touch").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the store can’t be read or written.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
