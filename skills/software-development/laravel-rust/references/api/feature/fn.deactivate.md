> Laravel Rust 0.1.4 · `laravel::feature::deactivate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.deactivate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#721)

[laravel](../index.md)::[feature](index.md)

# Function deactivate 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#721)

``` rust
pub async fn deactivate<F>(feature: F) -> Result<(), Error>where
    F: __Global + __For<<F as __Global>::Scope>,
```

Store the inactive value, `false` or `None`, for the application-wide feature.

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the store fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
