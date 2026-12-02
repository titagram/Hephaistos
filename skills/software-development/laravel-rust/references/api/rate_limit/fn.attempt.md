> Laravel Rust 0.1.4 · `laravel::rate_limit::attempt` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/rate_limit/fn.attempt.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#194)

[laravel](../index.md)::[rate_limit](index.md)

# Function attempt 

[Source](https://docs.rs/crate/laravel-rust-cache/0.1.4/source/src/rate_limit.rs#194)

``` rust
pub async fn attempt(
    key: &str,
    limit: Limit,
) -> Result<Result<Quota, TooManyAttempts>, Error>
```

Count an attempt for the key if it’s within the limit.

Returns the [`Quota`](struct.Quota.md "struct laravel::rate_limit::Quota") left after the attempt, or [`TooManyAttempts`](struct.TooManyAttempts.md "struct laravel::rate_limit::TooManyAttempts") without counting it. In a handler, `??` turns an attempt over the limit into a `429` response:

``` rust
use laravel::rate_limit::{self, Limit};

rate_limit::attempt("imports", Limit::per_hour(10)).await??;
```

<a id="errors"></a>

## [§](#errors)Errors

Fails when the cache store can’t be read or written, when it can’t compare and swap, or with a `500` when other attempts for the key keep changing the count after 100 tries.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
