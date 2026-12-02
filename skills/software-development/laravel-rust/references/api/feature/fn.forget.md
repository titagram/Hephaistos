> Laravel Rust 0.1.4 · `laravel::feature::forget` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.forget.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#737)

[laravel](../index.md)::[feature](index.md)

# Function forget 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#737)

``` rust
pub async fn forget<F>(feature: F) -> Result<(), Error>where
    F: __Global + __For<<F as __Global>::Scope>,
```

Delete the application-wide feature’s stored value, so the next check resolves it again.

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the store fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
