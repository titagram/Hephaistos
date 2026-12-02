> Laravel Rust 0.1.4 · `laravel::abort_if` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/fn.abort_if.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#738)

[laravel](index.md)

# Function abort_if 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#738)

``` rust
pub fn abort_if(
    condition: bool,
    status: impl IntoStatusCode,
) -> Result<(), Error>
```

Returns an HTTP error with the given status when `condition` is true.

``` rust
laravel::abort_if(!is_owner, 403)?;
```

<a id="errors"></a>

## [§](#errors)Errors

Returns an HTTP error with the status when `condition` is true.

<a id="panics"></a>

## [§](#panics)Panics

Panics when the number isn’t a status code, even when `condition` is false, so the mistake shows up on the first run.
