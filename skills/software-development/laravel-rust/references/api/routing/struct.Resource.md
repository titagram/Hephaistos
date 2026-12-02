> Laravel Rust 0.1.4 · `laravel::routing::Resource` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.Resource.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#109)

[laravel](../index.md)::[routing](index.md)

# Struct Resource 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#109)

``` rust
pub struct Resource { /* private fields */ }
```

A resource’s handlers, one for each action it handles, for [`Router::resource`](../prelude/struct.Router.md#method.resource "method laravel::prelude::Router::resource").

The [`resource!`](macro.resource.md "macro laravel::routing::resource") macro builds a `Resource` from a module’s handlers that are named after their actions. For handlers with other names, build one yourself. If you set an action twice, the later handler wins:

``` rust
fn routes(route: &mut Router) {
    route.resource("photos", Resource::new().index(list_photos));
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Resource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#129)

### `impl Resource`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#131)

#### `pub fn new() -> Resource`

A resource with no actions yet.

<a id="method.index"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#153)

#### `pub fn index<H, T>(self, handler: H) -> Resource`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Handle listing the resources: `GET /photos`.

<a id="method.create"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#153)

#### `pub fn create<H, T>(self, handler: H) -> Resource`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Handle showing the form for a new resource: `GET /photos/create`.

<a id="method.store"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#153)

#### `pub fn store<H, T>(self, handler: H) -> Resource`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Handle storing a new resource: `POST /photos`.

<a id="method.show"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#153)

#### `pub fn show<H, T>(self, handler: H) -> Resource`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Handle showing a resource: `GET /photos/{photo}`.

<a id="method.edit"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#153)

#### `pub fn edit<H, T>(self, handler: H) -> Resource`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Handle showing the form for editing a resource: `GET /photos/{photo}/edit`.

<a id="method.update"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#153)

#### `pub fn update<H, T>(self, handler: H) -> Resource`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Handle updating a resource: `PUT` and `PATCH /photos/{photo}`.

<a id="method.destroy"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#153)

#### `pub fn destroy<H, T>(self, handler: H) -> Resource`

where H: [Handler](trait.Handler.md)\<T\>, T: 'static,

Handle deleting a resource: `DELETE /photos/{photo}`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Resource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#164)

### `impl Debug for Resource`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#165)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Resource"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#107)

### `impl Default for Resource`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/resource.rs#107)

#### `fn default() -> Resource`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
