> Laravel Rust 0.1.4 · `laravel::session::csrf_token` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/fn.csrf_token.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#486)

[laravel](../index.md)::[session](index.md)

# Function csrf_token 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#486)

``` rust
pub fn csrf_token() -> Result<String, Error>
```

The current session’s CSRF token, for a form’s `_token` field or the `X-CSRF-TOKEN` header of JavaScript requests.

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` when the request has no session. Only routes in the `web` group start a session.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
