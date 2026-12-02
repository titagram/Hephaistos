> Laravel Rust 0.1.4 · `laravel::feature::fake_using` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.fake_using.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#887)

[laravel](../index.md)::[feature](index.md)

# Function fake_using 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#887)

``` rust
pub fn fake_using<F>(
    feature: F,
    using: impl for<'a> Fn(<F as Feature>::__Input<'a>) -> <F as Feature>::Value + Send + Sync + 'static,
)where
    F: Feature,
```

Make every check of the feature return what the closure returns, for the rest of the application’s life.

Use it when a test gives scopes different values. The closure takes what the feature’s function takes, such as `&User`, and returns the feature’s value:

``` rust
feature::fake_using(new_api, |user| user.id == 1);
```

The closure runs on every check, as the feature’s `before` hook does, and the store keeps nothing. As with the feature’s function, the closure doesn’t run for a guest when the feature takes `&User`, so the feature is inactive for guests.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
