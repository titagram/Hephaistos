> Laravel Rust 0.1.4 · `laravel::abort_unless` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/fn.abort_unless.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#765)

[laravel](index.md)

# Function abort_unless 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#765)

``` rust
pub fn abort_unless(
    condition: bool,
    status: impl IntoStatusCode,
) -> Result<(), Error>
```

Returns an HTTP error with the given status unless `condition` is true.

``` rust
laravel::abort_unless(is_owner, 403)?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an HTTP error with the status when `condition` is false.

<a id="panics"></a>

## [§](#panics)Panics

Panics when the number isn’t a status code, even when `condition` is true.
