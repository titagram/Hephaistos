> Laravel Rust 0.1.4 · `laravel::session::csrf_field` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/fn.csrf_field.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#503)

[laravel](../index.md)::[session](index.md)

# Function csrf_field 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#503)

``` rust
pub fn csrf_field() -> Result<Html, Error>
```

A hidden `_token` input that holds the session’s CSRF token, for a form in a view.

<a id="errors"></a>

## [§](#errors)Errors

Fails as [`csrf_token`](fn.csrf_token.md "fn laravel::session::csrf_token") does.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
