> Laravel Rust 0.1.4 · `laravel::rate_limit::check` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/rate_limit/fn.check.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#210)

[laravel](../index.md)::[rate_limit](index.md)

# Function check 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#210)

``` rust
pub async fn check(
    key: &str,
    limit: Limit,
) -> Result<Result<Quota, TooManyAttempts>, Error>
```

Say whether an attempt for the key would be within the limit, without counting one.

Returns the [`Quota`](struct.Quota.md "struct laravel::rate_limit::Quota") left now, or [`TooManyAttempts`](struct.TooManyAttempts.md "struct laravel::rate_limit::TooManyAttempts"). Count the attempt later with [`hit`](fn.hit.md "fn laravel::rate_limit::hit"), such as only when a login fails.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the cache store can’t be read.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
