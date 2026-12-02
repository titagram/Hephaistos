> Laravel Rust 0.1.4 · `laravel::auth::social::user` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/fn.user.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#463)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Function user 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#463)

``` rust
pub async fn user(provider: impl Into<Provider>) -> Result<User, Error>
```

Returns the profile of the user that the provider sent back, on the callback route. Each login’s callback works once.

<a id="errors"></a>

## [§](#errors)Errors

Fails with [`Error::Denied`](enum.Error.md#variant.Denied "variant laravel::auth::social::Error::Denied") when the user cancelled, [`Error::InvalidState`](enum.Error.md#variant.InvalidState "variant laravel::auth::social::Error::InvalidState") when the callback doesn’t match a login that this session started, [`Error::UnknownProvider`](enum.Error.md#variant.UnknownProvider "variant laravel::auth::social::Error::UnknownProvider") when no provider is registered under the name, [`Error::NotConfigured`](enum.Error.md#variant.NotConfigured "variant laravel::auth::social::Error::NotConfigured") when the provider’s credentials aren’t set, and [`Error::Provider`](enum.Error.md#variant.Provider "variant laravel::auth::social::Error::Provider") when the provider reports an error or its response fails verification.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context, or when the request has no session. Only routes in the `web` group start a session.
