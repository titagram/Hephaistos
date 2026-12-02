> Laravel Rust 0.1.4 · `laravel::abort` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/macro.abort.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#655)

[laravel](index.md)

# Macro abort 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#655)

``` rust
macro_rules! abort {
    ($status:expr $(,)?) => { ... };
    ($status:expr, $message:literal $(,)?) => { ... };
    ($status:expr, $format:literal, $($argument:tt)+) => { ... };
    ($status:expr, $message:expr $(,)?) => { ... };
}
```

Returns an HTTP error from the current function.

Pass the status as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode"), optionally followed by a message with `format!` arguments:

``` rust
fn update(authorized: bool) -> laravel::Result<&'static str> {
    if !authorized {
        laravel::abort!(403);
    }

    Ok("updated")
}

fn store(name: &str, taken: bool) -> laravel::Result<String> {
    if taken {
        laravel::abort!(409, "The name `{name}` is taken.");
    }

    Ok(name.to_owned())
}
```

`laravel::abort!(403)` is shorthand for `return Err(laravel::abort(403).into())`. To use the error as a value, such as to add [headers](struct.Error.md#method.with_header "method laravel::Error::with_header") to it, create it with the [`abort`](fn.abort.md "fn laravel::abort") function instead.

<a id="panics"></a>

## [§](#panics)Panics

Panics when the number isn’t a status code, such as `abort!(42)`.
