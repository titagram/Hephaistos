> Laravel Rust 0.1.4 · `laravel::http::middleware::HandleCors` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/middleware/struct.HandleCors.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#27)

[laravel](../../index.md)::[http](../index.md)::[middleware](index.md)

# Struct HandleCors 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#27)

``` rust
pub struct HandleCors { /* private fields */ }
```

Adds CORS headers to the responses for the paths in the `cors` [config section](../../config/cors/struct.Cors.md "struct laravel::config::cors::Cors"), which are `api/*` by default, and answers their preflight requests. It leaves other paths alone.

`HandleCors` is global middleware, so it runs before routing and answers preflight requests even though no route handles `OPTIONS`. A preflight is an `OPTIONS` request with an `Access-Control-Request-Method` header. Any other `OPTIONS` request reaches its route.

When the config allows any method or header, the response allows the methods and headers that the preflight asks for. With `credentials`, an allowed origin of “any” becomes the request’s own origin, because browsers refuse `*` with credentials.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-HandleCors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#26)

### `impl Debug for HandleCors`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#26)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-HandleCors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#26)

### `impl Default for HandleCors`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#26)

#### `fn default() -> HandleCors`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-HandleCors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#37)

### `impl Middleware for HandleCors`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/cors.rs#38)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../trait.Middleware.md#tymethod.handle)
