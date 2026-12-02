> Laravel Rust 0.1.4 · `laravel::auth::RequireVerifiedEmail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.RequireVerifiedEmail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#203)

[laravel](../index.md)::[auth](index.md)

# Struct RequireVerifiedEmail 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#203)

``` rust
pub struct RequireVerifiedEmail;
```

Middleware that lets through only users who have verified their email address. Users whose type doesn’t derive [`MustVerifyEmail`](trait.MustVerifyEmail.md "trait laravel::auth::MustVerifyEmail") always get through.

It sends a user who hasn’t verified their email to the handler marked [`#[laravel::auth::page(verification_notice)]`](attr.page.md "attr laravel::auth::page"). For a `GET` request, the session remembers the page for [`Redirect::intended`](../http/struct.Redirect.md#method.intended "associated function laravel::http::Redirect::intended"). A request that expects JSON, or any request in an application without a notice page, gets a `403` instead. A guest gets the response that [`Authenticate`](struct.Authenticate.md "struct laravel::auth::Authenticate") gives one.

``` rust
use laravel::auth::{Authenticate, RequireVerifiedEmail};

route.get("/billing", show).middleware(Authenticate).middleware(RequireVerifiedEmail);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RequireVerifiedEmail"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#202)

### `impl Clone for RequireVerifiedEmail`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#202)

#### `fn clone(&self) -> RequireVerifiedEmail`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-RequireVerifiedEmail"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#202)

### `impl Copy for RequireVerifiedEmail`

<a id="impl-Debug-for-RequireVerifiedEmail"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#202)

### `impl Debug for RequireVerifiedEmail`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#202)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-RequireVerifiedEmail"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#202)

### `impl Default for RequireVerifiedEmail`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#202)

#### `fn default() -> RequireVerifiedEmail`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-RequireVerifiedEmail"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#205)

### `impl Middleware for RequireVerifiedEmail`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#206)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../http/trait.Middleware.md#tymethod.handle)
