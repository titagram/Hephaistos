> Laravel Rust 0.1.4 · `laravel::routing::RouteInfo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.RouteInfo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#148)

[laravel](../index.md)::[routing](index.md)

# Struct RouteInfo 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#148)

``` rust
#[non_exhaustive]pub struct RouteInfo {
    pub methods: Vec<String>,
    pub uri: String,
    pub domain: Option<String>,
    pub handler: String,
    pub middleware: Vec<String>,
}
```

A route as `route:list` shows it, from a [`RouteTable`](struct.RouteTable.md "struct laravel::routing::RouteTable").

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.methods"></a>

[§](#structfield.methods)`methods: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The HTTP methods, including `HEAD` for a `GET` route. A route that accepts every method that [`Router::any`](../prelude/struct.Router.md#method.any "method laravel::prelude::Router::any") accepts has `["ANY"]`.

<a id="structfield.uri"></a>

[§](#structfield.uri)`uri: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The URI pattern.

<a id="structfield.domain"></a>

[§](#structfield.domain)`domain: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The domain pattern, or `None` for routes on any host.

<a id="structfield.handler"></a>

[§](#structfield.handler)`handler: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The path of the handler, such as `app::http::handlers::users::show`. A route without a handler has a description instead, such as `view about`.

<a id="structfield.middleware"></a>

[§](#structfield.middleware)`middleware: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The type names of the route’s middleware, outermost first.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RouteInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#146)

### `impl Clone for RouteInfo`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#146)

#### `fn clone(&self) -> RouteInfo`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RouteInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#146)

### `impl Debug for RouteInfo`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#146)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Serialize-for-RouteInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#146)

### `impl Serialize for RouteInfo`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/table.rs#146)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
