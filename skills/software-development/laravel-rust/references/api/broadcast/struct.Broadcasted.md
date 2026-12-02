> Laravel Rust 0.1.4 · `laravel::broadcast::Broadcasted` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/struct.Broadcasted.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#14)

[laravel](../index.md)::[broadcast](index.md)

# Struct Broadcasted 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#14)

``` rust
#[non_exhaustive]pub struct Broadcasted {
    pub name: String,
    pub channels: Vec<String>,
    pub payload: Value,
    pub socket: Option<String>,
    pub connection: String,
    pub queued: bool,
}
```

A broadcast that a [`BroadcastFake`](struct.BroadcastFake.md "struct laravel::broadcast::BroadcastFake") recorded.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The event name subscribers listen for.

<a id="structfield.channels"></a>

[§](#structfield.channels)`channels: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The channels, with their `private-` or `presence-` prefixes, such as `private-orders.42`.

<a id="structfield.payload"></a>

[§](#structfield.payload)`payload: `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)

The JSON object subscribers receive.

<a id="structfield.socket"></a>

[§](#structfield.socket)`socket: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The socket ID left out of the broadcast, if any.

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The broadcast connection’s name.

<a id="structfield.queued"></a>

[§](#structfield.queued)`queued: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the broadcast would go through the queue, rather than publish immediately.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Broadcasted"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#12)

### `impl Clone for Broadcasted`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#12)

#### `fn clone(&self) -> Broadcasted`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Broadcasted"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#12)

### `impl Debug for Broadcasted`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#12)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
