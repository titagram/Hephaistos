> Laravel Rust 0.1.4 · `laravel::feature::value` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.value.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#664)

[laravel](../index.md)::[feature](index.md)

# Function value 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#664)

``` rust
pub async fn value<F>(feature: F) -> Result<<F as __Flag>::Value, Error>where
    F: __Global + __For<<F as __Global>::Scope>,
```

The application-wide feature’s value, which is `bool`, or `Option<T>` for a rich value.

For an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag"), the value is JSON, and `false` when the feature is inactive.

<a id="errors"></a>

## [§](#errors)Errors

Returns the same errors as [`active`](fn.active.md "fn laravel::feature::active").

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
