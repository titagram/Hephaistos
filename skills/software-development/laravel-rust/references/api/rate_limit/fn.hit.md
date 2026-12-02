> Laravel Rust 0.1.4 · `laravel::rate_limit::hit` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/rate_limit/fn.hit.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#224)

[laravel](../index.md)::[rate_limit](index.md)

# Function hit 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#224)

``` rust
pub async fn hit(key: &str, limit: Limit) -> Result<(), Error>
```

Count an attempt for the key, whether or not it’s within the limit.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the cache store can’t be read or written, when it can’t compare and swap, or with a `500` when other attempts for the key keep changing the count after 100 tries.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
