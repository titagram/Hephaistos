> Laravel Rust 0.1.4 · `laravel::http::Next` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Next.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#100)

[laravel](../index.md)::[http](index.md)

# Struct Next 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#100)

``` rust
pub struct Next { /* private fields */ }
```

The rest of the middleware stack and the route’s handler, passed to [`Middleware::handle`](trait.Middleware.md#tymethod.handle "method laravel::http::Middleware::handle").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Next"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#109)

### `impl Next`

<a id="method.run"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#114)

#### `pub async fn run(self, request: Request) -> Response`

Pass the request to the rest of the stack and return the stack’s response.

The error handler has already rendered any error from later in the stack, so the response may be an error page.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Next"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#293)

### `impl Debug for Next`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#294)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
