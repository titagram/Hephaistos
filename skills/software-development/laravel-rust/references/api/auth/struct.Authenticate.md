> Laravel Rust 0.1.4 · `laravel::auth::Authenticate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.Authenticate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#29)

[laravel](../index.md)::[auth](index.md)

# Struct Authenticate 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#29)

``` rust
pub struct Authenticate;
```

Middleware that lets through only users the session guard logged in.

It sends a guest to the handler marked [`#[laravel::auth::page(login)]`](attr.page.md "attr laravel::auth::page"). For a `GET` request, the session remembers the page for [`Redirect::intended`](../http/struct.Redirect.md#method.intended "associated function laravel::http::Redirect::intended"). A request that expects JSON, or any request in an application without a login page, gets a `401` instead.

``` rust
use laravel::auth::Authenticate;

route.get("/dashboard", show).middleware(Authenticate);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Authenticate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#97)

### `impl Authenticate`

<a id="method.via"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#127)

#### `pub fn via<G>() -> AuthenticateVia<G>`

where G: [RequestGuard](trait.RequestGuard.md),

Lets through only requests that a [`RequestGuard`](trait.RequestGuard.md "trait laravel::auth::RequestGuard") authenticates, such as by an API key. Other requests get the response that [`Authenticate`](struct.Authenticate.md "struct laravel::auth::Authenticate") gives a guest. The middleware resolves the guard from the container, so register the guard as a service, such as with `#[singleton]`. On these routes, [`Auth`](struct.Auth.md "struct laravel::auth::Auth") returns the user that the guard found.

``` rust
use laravel::auth::Authenticate;

route.get("/orders", index).middleware(Authenticate::via::<ApiKeys>());
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Authenticate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#28)

### `impl Clone for Authenticate`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#28)

#### `fn clone(&self) -> Authenticate`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Authenticate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#28)

### `impl Copy for Authenticate`

<a id="impl-Debug-for-Authenticate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#28)

### `impl Debug for Authenticate`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#28)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Authenticate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#28)

### `impl Default for Authenticate`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#28)

#### `fn default() -> Authenticate`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-Authenticate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#31)

### `impl Middleware for Authenticate`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#32)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../http/trait.Middleware.md#tymethod.handle)
