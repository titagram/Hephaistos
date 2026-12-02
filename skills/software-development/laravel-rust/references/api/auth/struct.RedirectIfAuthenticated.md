> Laravel Rust 0.1.4 · `laravel::auth::RedirectIfAuthenticated` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.RedirectIfAuthenticated.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#165)

[laravel](../index.md)::[auth](index.md)

# Struct RedirectIfAuthenticated 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#165)

``` rust
pub struct RedirectIfAuthenticated;
```

Middleware that redirects users whom the session guard logged in to the handler marked [`#[laravel::auth::page(home)]`](attr.page.md "attr laravel::auth::page"), or to `/` when no handler has that mark. Use it on pages that only guests need, such as the login page.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RedirectIfAuthenticated"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#164)

### `impl Clone for RedirectIfAuthenticated`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#164)

#### `fn clone(&self) -> RedirectIfAuthenticated`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-RedirectIfAuthenticated"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#164)

### `impl Copy for RedirectIfAuthenticated`

<a id="impl-Debug-for-RedirectIfAuthenticated"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#164)

### `impl Debug for RedirectIfAuthenticated`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#164)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-RedirectIfAuthenticated"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#164)

### `impl Default for RedirectIfAuthenticated`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#164)

#### `fn default() -> RedirectIfAuthenticated`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Middleware-for-RedirectIfAuthenticated"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#167)

### `impl Middleware for RedirectIfAuthenticated`

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/middleware.rs#168)

#### `async fn handle(&self, request: Request, next: Next) -> Result<Response, Error>`

Handle the request, usually by passing it to `next` and returning its response. [Read more](../http/trait.Middleware.md#tymethod.handle)
