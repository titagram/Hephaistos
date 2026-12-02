> Laravel Rust 0.1.4 · `laravel::abort` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/fn.abort.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#694)

[laravel](index.md)

# Function abort 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#694)

``` rust
pub fn abort(status: impl IntoStatusCode) -> Error
```

Creates an HTTP error with the given status, as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode").

The error’s message is the status’s reason, such as `Not Found`. To return the error right away, use the [`abort!`](macro.abort.md "macro laravel::abort") macro.

``` rust
fn show(id: u64) -> laravel::Result<String> {
    let user = find(id).ok_or_else(|| laravel::abort(404))?;

    Ok(user)
}
```

<a id="panics"></a>

## [§](#panics)Panics

Panics when the number isn’t a status code, such as `abort(42)`.
