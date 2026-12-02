> Laravel Rust 0.1.4 · `laravel::http::IntoStatusCode` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/trait.IntoStatusCode.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/status.rs#5)

[laravel](../index.md)::[http](index.md)

# Trait IntoStatusCode 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/status.rs#5)

``` rust
pub trait IntoStatusCode {
    // Required method
    fn into_status_code(self) -> StatusCode;
}
```

A status code given as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode"), so `abort(404)` and `abort(StatusCode::NOT_FOUND)` both work.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_status_code"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/status.rs#12)

#### `fn into_status_code(self) -> StatusCode`

Returns the status code.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when a number isn’t a status code from 100 to 999. Such a number is a mistake in the code, like an unknown `StatusCode` constant.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoStatusCode-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/status.rs#21)

### `impl IntoStatusCode for u16`

<a id="method.into_status_code"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/status.rs#23)

#### `fn into_status_code(self) -> StatusCode`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoStatusCode-for-StatusCode"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/status.rs#15)

### `impl IntoStatusCode for StatusCode`
