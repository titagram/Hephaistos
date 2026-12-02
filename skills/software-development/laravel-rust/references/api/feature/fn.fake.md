> Laravel Rust 0.1.4 · `laravel::feature::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#851)

[laravel](../index.md)::[feature](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#851)

``` rust
pub fn fake<F>(feature: F, value: <F as Feature>::Value)where
    F: Feature,
```

Make every check of the feature return this value, for every scope, for the rest of the application’s life.

The fake doesn’t read or write the store. Use it in tests, where each test gets an application of its own.

``` rust
feature::fake(new_api, true);
```

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context, or if the value doesn’t serialize.
