> Laravel Rust 0.1.4 · `laravel::feature::activate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.activate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#680)

[laravel](../index.md)::[feature](index.md)

# Function activate 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#680)

``` rust
pub async fn activate<F>(feature: F) -> Result<(), Error>where
    F: __Global + __For<<F as __Global>::Scope> + __Activate,
```

Store `true` for the application-wide feature.

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the store fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
