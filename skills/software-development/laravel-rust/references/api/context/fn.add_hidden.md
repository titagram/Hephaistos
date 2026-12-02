> Laravel Rust 0.1.4 · `laravel::context::add_hidden` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.add_hidden.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#61)

[laravel](../index.md)::[context](index.md)

# Function add_hidden 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#61)

``` rust
pub fn add_hidden(key: &str, value: impl Serialize)
```

Adds a value to the current context that log lines don’t carry, such as a token that only your own code reads.

Read the value with [`get_hidden`](fn.get_hidden.md "fn laravel::context::get_hidden").

If the value can’t be serialized as JSON, `add_hidden` logs an error and leaves the context unchanged.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application.
