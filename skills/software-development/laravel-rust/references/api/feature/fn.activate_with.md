> Laravel Rust 0.1.4 · `laravel::feature::activate_with` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.activate_with.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#705)

[laravel](../index.md)::[feature](index.md)

# Function activate_with 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#705)

``` rust
pub async fn activate_with<F, T>(feature: F, value: T) -> Result<(), Error>where
    F: __Global + __For<<F as __Global>::Scope> + __ActivateWith<T>,
```

Store `Some(value)` for the application-wide feature.

``` rust
feature::activate_with(purchase_button, "tart-orange".to_owned()).await?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the value doesn’t serialize, if the store fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
