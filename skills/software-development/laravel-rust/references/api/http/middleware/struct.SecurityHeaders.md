> Laravel Rust 0.1.4 · `laravel::http::middleware::SecurityHeaders` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.SecurityHeaders.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#39)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct SecurityHeaders 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#39)

``` rust
pub struct SecurityHeaders;
```

Adds two security headers to every response:

- `X-Frame-Options: SAMEORIGIN`, so only your own pages may show your pages in a frame. This stops other sites from hiding your pages inside theirs to trick users into clicking.
- `X-Content-Type-Options: nosniff`, so browsers use the `Content-Type` you send instead of guessing one from the content. This stops an uploaded file from running as a script.

`SecurityHeaders` is global middleware, so error pages and files from `public/` carry the headers too. A header that the response already has wins.

Global middleware run before routing, so a route can’t skip them. To let other sites frame a page, such as an embeddable widget, move `SecurityHeaders` into the `web` group, then exclude it from the widget’s route:

``` rust
use laravel::http::MiddlewareConfig;
use laravel::http::middleware::SecurityHeaders;
use laravel::routing::Router;

fn configure(middleware: &mut MiddlewareConfig) {
    middleware.remove::<SecurityHeaders>().web(|web| {
        web.prepend(SecurityHeaders);
    });
}

fn routes(route: &mut Router) {
    route.get("/widget", widget).without_middleware::<SecurityHeaders>();
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SecurityHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#38)

### `impl Clone for SecurityHeaders`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#38)

#### `fn clone(&self) -> SecurityHeaders`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-SecurityHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#38)

### `impl Copy for SecurityHeaders`

<a id="impl-Debug-for-SecurityHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#38)

### `impl Debug for SecurityHeaders`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#38)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SecurityHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#38)

### `impl Default for SecurityHeaders`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#38)

#### `fn default() -> SecurityHeaders`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-SecurityHeaders"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#41)

### `impl Middleware for SecurityHeaders`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/security.rs#42)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
