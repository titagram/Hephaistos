> Laravel Rust 0.1.4 · `laravel::feature::all` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.all.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#755)

[laravel](../index.md)::[feature](index.md)

# Function all 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#755)

``` rust
pub async fn all() -> Result<Map<String, Value>, Error>
```

The value of every application-wide feature as JSON, keyed by stored name.

Inactive values are `false`. To list a scope’s features, use that scope’s [`Features::all`](struct.Features.md#method.all "method laravel::feature::Features::all").

<a id="errors"></a>

## [§](#errors)Errors

Returns the same errors as [`active`](fn.active.md "fn laravel::feature::active"), for any of the features.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside an application context.
