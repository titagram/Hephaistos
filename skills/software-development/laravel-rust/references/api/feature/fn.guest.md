> Laravel Rust 0.1.4 · `laravel::feature::guest` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.guest.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#782)

[laravel](../index.md)::[feature](index.md)

# Function guest 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#782)

``` rust
pub fn guest<S>() -> Features<'static, S>where
    S: HasFeatures,
```

Features of the scope type `S` for a visitor who isn’t logged in.

A feature that takes `Option<&User>` runs for guests with `None`, and every guest shares its value. A feature that takes `&User` is inactive for guests, and changing it for a guest returns an error.

``` rust
let features = match &user {
    Some(user) => user.features(),
    None => feature::guest::<User>(),
};

let banner = features.active(holiday_banner).await?;
```
