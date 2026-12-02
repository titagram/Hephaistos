> Laravel Rust 0.1.4 · `laravel::http::MiddlewareGroup` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.MiddlewareGroup.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#330)

[laravel](../index.md)::[http](index.md)

# Struct MiddlewareGroup 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#330)

``` rust
pub struct MiddlewareGroup { /* private fields */ }
```

An ordered list of middleware. The first middleware runs first and wraps the rest.

You may attach a group anywhere that middleware may go, such as a route, a route group, or [`MiddlewareConfig::web`](struct.MiddlewareConfig.md#method.web "method laravel::http::MiddlewareConfig::web"):

``` rust
fn admin() -> MiddlewareGroup {
    MiddlewareGroup::new().with(Authenticate).with(EnsureAdmin)
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#334)

### `impl MiddlewareGroup`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#337)

#### `pub fn new() -> MiddlewareGroup`

An empty group.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#343)

#### `pub fn with(self, middleware: impl IntoMiddleware) -> MiddlewareGroup`

Add middleware to the end of the group, and return the group.

<a id="method.append"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#349)

#### `pub fn append( &mut self, middleware: impl IntoMiddleware, ) -> &mut MiddlewareGroup`

Add middleware to the end of the group, so it runs last.

<a id="method.prepend"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#355)

#### `pub fn prepend( &mut self, middleware: impl IntoMiddleware, ) -> &mut MiddlewareGroup`

Add middleware to the start of the group, so it runs first.

<a id="method.remove"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#362)

#### `pub fn remove<M>(&mut self) -> &mut MiddlewareGroup`

where M: 'static,

Remove every middleware of the given type. The type is a [`Middleware`](trait.Middleware.md "trait laravel::http::Middleware"), or a tower layer named by its own type, such as `CorsLayer`, or as `Layer<CorsLayer>`.

<a id="method.replace"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#377)

#### `pub fn replace( &mut self, middleware: impl IntoMiddleware, ) -> &mut MiddlewareGroup`

Replace the middleware of the same type, keeping its position. If the group has no middleware of that type, it stays as it is.

<a id="method.contains"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#391)

#### `pub fn contains<M>(&self) -> bool`

where M: 'static,

Whether the group has middleware of the given type. The type is a [`Middleware`](trait.Middleware.md "trait laravel::http::Middleware"), or a tower layer named by its own type or as `Layer<L>`.

<a id="method.names"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#397)

#### `pub fn names(&self) -> impl ExactSizeIterator`

The full type names of the middleware, such as `laravel::http::middleware::TrimStrings`, in the order they run.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#403)

#### `pub const fn is_empty(&self) -> bool`

Whether the group is empty.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#329)

### `impl Clone for MiddlewareGroup`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#329)

#### `fn clone(&self) -> MiddlewareGroup`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#485)

### `impl Debug for MiddlewareGroup`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#486)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#329)

### `impl Default for MiddlewareGroup`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#329)

#### `fn default() -> MiddlewareGroup`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-IntoMiddleware-for-MiddlewareGroup"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#499)

### `impl IntoMiddleware for MiddlewareGroup`

<a id="method.into_group"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#500)

#### `fn into_group(self) -> MiddlewareGroup`

Convert into a group.
