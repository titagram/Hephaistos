> Laravel Rust 0.1.4 · `laravel::queue::MiddlewareGroup` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.MiddlewareGroup.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#83)

[laravel](../index.md)::[queue](index.md)

# Struct MiddlewareGroup 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#83)

``` rust
pub struct MiddlewareGroup { /* private fields */ }
```

An ordered list of job middleware, where the first middleware runs first and wraps the rest.

A job’s `middleware` method usually returns one middleware or a tuple of middleware. Build a group to share a list between jobs, or to decide which middleware to add at run time.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#92)

### `impl MiddlewareGroup`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#95)

#### `pub fn new() -> MiddlewareGroup`

Create an empty group.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#101)

#### `pub fn with(self, middleware: impl IntoMiddleware) -> MiddlewareGroup`

Add middleware to the end of the group, so that it runs after the middleware already in it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#116)

### `impl Debug for MiddlewareGroup`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#117)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#82)

### `impl Default for MiddlewareGroup`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#82)

#### `fn default() -> MiddlewareGroup`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-IntoMiddleware-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#159)

### `impl IntoMiddleware for MiddlewareGroup`

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/middleware.rs#160)

#### `fn into_group(self) -> MiddlewareGroup`

Convert the value into a middleware group.
