> Laravel Rust 0.1.4 · `laravel::auth::social::redirect` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/fn.redirect.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#308)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Function redirect 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#308)

``` rust
pub fn redirect(provider: impl Into<Provider>) -> Result<Redirect>
```

Sends the user to the provider to log in, with the provider’s default scopes. For an Inertia visit, such as one from a `<Link>`, it responds with a `409` and `X-Inertia-Location`, so that the browser goes to the provider with a full page load.

<a id="errors"></a>

## [§](#errors)Errors

Fails with [`Error::UnknownProvider`](enum.Error.md#variant.UnknownProvider "variant laravel::auth::social::Error::UnknownProvider") when no provider is registered under the name, [`Error::NotConfigured`](enum.Error.md#variant.NotConfigured "variant laravel::auth::social::Error::NotConfigured") when the provider’s credentials aren’t set, and with a server error when the request has no session. Only routes in the `web` group start a session.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
