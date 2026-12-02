> Laravel Rust 0.1.4 · `laravel::report` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/fn.report.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#926)

[laravel](index.md)

# Function report 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/error.rs#926)

``` rust
pub fn report(error: impl Into<Error>)
```

Reports an error and lets the caller carry on.

Use `report` for an error that the application can recover from but someone should know about:

``` rust
async fn recommendations() -> Vec<Product> {
    fetch_recommendations().await.unwrap_or_else(|error| {
        laravel::report(error);
        Vec::new()
    })
}
```

`report` handles the error the way it handles the error of a failed request. It logs the error with the request’s fields and [context](context/fn.add.md "fn laravel::context::add"), then passes it to the [reporters](errors/struct.Errors.md#method.report_all). It skips expected outcomes, such as a `404`, and error types that the application [doesn’t report](errors/struct.Errors.md#method.dont_report).

Outside the application, such as in a task spawned without its [`Context`](context/struct.Context.md "struct laravel::context::Context"), `report` only logs the error.
