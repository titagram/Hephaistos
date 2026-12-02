> Laravel Rust 0.1.4 · `laravel::feature::active` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.active.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#646)

[laravel](../index.md)::[feature](index.md)

# Function active 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#646)

``` rust
pub async fn active<F>(feature: F) -> Result<bool, Error>where
    F: __Global + __For<<F as __Global>::Scope>,
```

Whether the application-wide feature is active, meaning its value is `true`, or `Some` for a rich value.

``` rust
if feature::active(maintenance_banner).await? {
    // ...
}
```

Check a feature of another scope through the scope, as in `user.features().active(new_api)`. Passing a scoped feature to this function doesn’t compile:

[ⓘ](fn.active.md)

``` rust
#[flag]
pub fn new_api(_user: &User) -> bool { true }

async fn check() -> laravel::Result<bool> {
    feature::active(new_api).await
}
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the store or the feature’s function fails, or if an [`AnyFlag`](struct.AnyFlag.md "struct laravel::feature::AnyFlag") doesn’t fit.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
