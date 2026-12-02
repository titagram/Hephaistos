> Laravel Rust 0.1.4 · `laravel::routing::RouteTable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.RouteTable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#166)

[laravel](../index.md)::[routing](index.md)

# Struct RouteTable 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#166)

``` rust
pub struct RouteTable { /* private fields */ }
```

The application’s routes, including fallbacks, from [`Application::routes`](../foundation/struct.Application.md#method.routes).

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RouteTable"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#171)

### `impl RouteTable`

<a id="method.iter"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#173)

#### `pub fn iter(&self) -> impl Iterator<Item = &RouteInfo>`

The routes in registration order, then the fallbacks.

<a id="method.len"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#179)

#### `pub const fn len(&self) -> usize`

The number of routes.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#185)

#### `pub const fn is_empty(&self) -> bool`

Whether there are no routes.

<a id="method.handled_by"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#190)

#### `pub fn handled_by<H, T>(&self, handler: H) -> impl Iterator<Item = &RouteInfo>`

where H: [RouteHandler](trait.RouteHandler.md)\<T\>,

The routes a handler handles.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-RouteTable"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#165)

### `impl Debug for RouteTable`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#165)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-RouteTable"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#165)

### `impl Default for RouteTable`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#165)

#### `fn default() -> RouteTable`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
