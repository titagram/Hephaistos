> Laravel Rust 0.1.4 · `laravel::workflow::fatal` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/fn.fatal.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1145)

[laravel](../index.md)::[workflow](index.md)

# Function fatal 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#1145)

``` rust
pub fn fatal(error: impl Into<Error>) -> Error
```

Mark a step’s error as final, so the step fails without another try.

Use it for errors that a retry can’t fix, such as a card the bank declined.

``` rust
use laravel::workflow;

async fn charge_card() -> laravel::Result<String> {
    charge().await.map_err(workflow::fatal)
}
```
