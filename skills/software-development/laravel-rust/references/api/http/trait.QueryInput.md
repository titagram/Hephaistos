> Laravel Rust 0.1.4 · `laravel::http::QueryInput` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/trait.QueryInput.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#44)

[laravel](../index.md)::[http](index.md)

# Trait QueryInput 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#44)

``` rust
pub trait QueryInput: Validate { }
```

A struct that can be read from a request’s query string with [`Query`](struct.Query.md "struct laravel::prelude::Query") or [`Request::query`](struct.Request.md#method.query "method laravel::http::Request::query").

Mark a struct with `#[laravel::query]` to implement this trait together with `Deserialize` and [`Validate`](../validation/trait.Validate.md "trait laravel::validation::Validate"). Fields with a fallback (`Option<T>`, `Sometimes<T>`, `#[default]`, `#[default = expr]`, or `#[serde(default)]`) are lenient: missing, blank, or invalid values fall back to `None`, `Missing`, or their default. Fields without a fallback are required and fail with `400 Bad Request` when missing or invalid.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
