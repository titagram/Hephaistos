> Laravel Rust 0.1.4 · `laravel::abort_with` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/fn.abort_with.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#716)

[laravel](index.md)

# Function abort_with 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#716)

``` rust
pub fn abort_with(
    status: impl IntoStatusCode,
    message: impl Into<String>,
) -> Error
```

Creates an HTTP error with the given status and message.

When the status is a client error, such as `409`, the response shows the message.

``` rust
fn store(taken: bool) -> laravel::Result<()> {
    if taken {
        return Err(laravel::abort_with(409, "That name is taken."));
    }

    Ok(())
}
```

<a id="panics"></a>

## [§](#panics)Panics

Panics when the number isn’t a status code.
