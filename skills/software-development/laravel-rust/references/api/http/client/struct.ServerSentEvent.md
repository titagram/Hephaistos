> Laravel Rust 0.1.4 · `laravel::http::client::ServerSentEvent` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/struct.ServerSentEvent.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#273)

[laravel](../../index.md)::[http](../index.md)::[client](index.md)

# Struct ServerSentEvent 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#273)

``` rust
pub struct ServerSentEvent { /* private fields */ }
```

One server-sent event, with its data, and with its name and ID when the server sent them.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ServerSentEvent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#279)

### `impl ServerSentEvent`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#281)

#### `pub fn name(&self) -> Option<&str>`

The event’s name, from its `event:` field.

<a id="method.data"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#286)

#### `pub fn data(&self) -> &str`

The event’s data, from its `data:` fields, joined with line breaks.

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#291)

#### `pub fn id(&self) -> Option<&str>`

The last event ID that the server sent, from an `id:` field.

<a id="method.json"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#300)

#### `pub fn json<T>(&self) -> Result<T, Error>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

The event’s data decoded as JSON.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the data isn’t JSON of this type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ServerSentEvent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#272)

### `impl Clone for ServerSentEvent`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#272)

#### `fn clone(&self) -> ServerSentEvent`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ServerSentEvent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#272)

### `impl Debug for ServerSentEvent`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#272)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ServerSentEvent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#272)

### `impl Eq for ServerSentEvent`

<a id="impl-PartialEq-for-ServerSentEvent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#272)

### `impl PartialEq for ServerSentEvent`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#272)

#### `fn eq(&self, other: &ServerSentEvent) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ServerSentEvent"></a>

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/client/stream.rs#272)

### `impl StructuralPartialEq for ServerSentEvent`
