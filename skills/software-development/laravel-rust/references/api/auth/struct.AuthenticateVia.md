> Laravel Rust 0.1.4 · `laravel::auth::AuthenticateVia` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.AuthenticateVia.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#133)

[laravel](../index.md)::[auth](index.md)

# Struct AuthenticateVia 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#133)

``` rust
pub struct AuthenticateVia<G>(/* private fields */);
```

Lets through only requests that a [`RequestGuard`](trait.RequestGuard.md "trait laravel::auth::RequestGuard") authenticates. See [`Authenticate::via`](struct.Authenticate.md#method.via "associated function laravel::auth::Authenticate::via").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-AuthenticateVia%3CG%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#135)

### impl\<G\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [AuthenticateVia](struct.AuthenticateVia.md)\<G\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#136)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Middleware-for-AuthenticateVia%3CG%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#143)

### impl\<G\> [Middleware](../http/trait.Middleware.md) for [AuthenticateVia](struct.AuthenticateVia.md)\<G\>

where G: [RequestGuard](trait.RequestGuard.md),

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#144)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../http/trait.Middleware.md#tymethod.handle)
