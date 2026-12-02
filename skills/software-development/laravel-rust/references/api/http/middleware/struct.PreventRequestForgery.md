> Laravel Rust 0.1.4 · `laravel::http::middleware::PreventRequestForgery` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.PreventRequestForgery.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#45)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct PreventRequestForgery 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#45)

``` rust
pub struct PreventRequestForgery { /* private fields */ }
```

Rejects cross-site requests that change state, with a `419` response.

`GET`, `HEAD`, and `OPTIONS` requests always pass. Any other request passes when the browser says it comes from the same origin, with `Sec-Fetch-Site: same-origin`. Otherwise, the request must carry the session’s CSRF token in one of three places: a `_token` field, an `X-CSRF-TOKEN` header, or the `X-XSRF-TOKEN` header that JavaScript clients, including Inertia, send from the `XSRF-TOKEN` cookie. The middleware sets that cookie on every response.

`PreventRequestForgery` reads the session, so it must run after [`StartSession`](../../session/struct.StartSession.md "struct laravel::session::StartSession"), as it does in the `web` group. Without a session, it responds with a `500`.

When a request carries more than one token, the `_token` field wins, then `X-CSRF-TOKEN`, then `X-XSRF-TOKEN`. The middleware looks for `_token` only in form and JSON bodies. It never reads the body of a route without a body limit, such as a route with [`LimitBody::none`](struct.LimitBody.md#method.none "associated function laravel::http::middleware::LimitBody::none"), so send the token in a header for those routes. In a multipart form, the middleware reads a `_token` field that comes before the first file without consuming the upload. A `_token` after a file counts only when the request has no token header.

``` rust
use laravel::http::MiddlewareConfig;
use laravel::http::middleware::PreventRequestForgery;

fn configure(middleware: &mut MiddlewareConfig) {
    middleware.replace(PreventRequestForgery::new().except(["webhooks/*"]));
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PreventRequestForgery"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#51)

### `impl PreventRequestForgery`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#55)

#### `pub fn new() -> PreventRequestForgery`

Protect every path, with the CSRF token as a fallback when the origin check fails. This is the default in the `web` group.

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#62)

#### `pub fn except<I, S>(self, paths: I) -> PreventRequestForgery`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Leave these paths unprotected. A `*` is a wildcard, as in `webhooks/*`. Leading and trailing slashes don’t matter.

<a id="method.origin_only"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#77)

#### `pub const fn origin_only(self) -> PreventRequestForgery`

Check only `Sec-Fetch-Site`, with no CSRF token fallback, and stop setting the `XSRF-TOKEN` cookie. A request that fails the check gets a `403`.

Browsers send `Sec-Fetch-Site` only over HTTPS, so with this setting, every state-changing request over plain HTTP fails.

<a id="method.allow_same_site"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#85)

#### `pub const fn allow_same_site(self) -> PreventRequestForgery`

Also accept `Sec-Fetch-Site: same-site`, for requests from other subdomains of the same site.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-PreventRequestForgery"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#44)

### `impl Clone for PreventRequestForgery`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#44)

#### `fn clone(&self) -> PreventRequestForgery`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-PreventRequestForgery"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#44)

### `impl Debug for PreventRequestForgery`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#44)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-PreventRequestForgery"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#44)

### `impl Default for PreventRequestForgery`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#44)

#### `fn default() -> PreventRequestForgery`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-PreventRequestForgery"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#137)

### `impl Middleware for PreventRequestForgery`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/forgery.rs#138)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
