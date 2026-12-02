> Laravel Rust 0.1.4 · `laravel::feature::load` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.load.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#815)

[laravel](../index.md)::[feature](index.md)

# Function load 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#815)

``` rust
pub async fn load<'s, F>(
    feature: F,
    scopes: impl IntoIterator<Item = &'s <F as Feature>::Scope>,
) -> Result<(), Error>where
    F: Feature,
```

Read the feature’s values for many scopes with one store query, and resolve the missing ones.

Later checks for those scopes in the same context don’t query the store. Scopes that this context already checked keep their values.

``` rust
feature::load(billing_v2, &teams).await?;

for team in &teams {
    let billing = team.features().active(billing_v2).await?;
    // ...
}
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the store or the feature’s function fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
