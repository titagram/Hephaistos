> Laravel Rust 0.1.4 · `laravel::db::EncodedJson` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.EncodedJson.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#189)

[laravel](../index.md)::[db](index.md)

# Struct EncodedJson 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#189)

``` rust
pub struct EncodedJson(/* private fields */);
```

The JSON that a [`Value::Json`](enum.Value.md#variant.Json "variant laravel::db::Value::Json") binds, or the error from serializing it. The query returns that error when it executes.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-EncodedJson"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#188)

### `impl Clone for EncodedJson`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#188)

#### `fn clone(&self) -> EncodedJson`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-EncodedJson"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#188)

### `impl Debug for EncodedJson`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#188)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-PartialEq-for-EncodedJson"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#192)

### `impl PartialEq for EncodedJson`

Equal when both hold the same JSON. A serialization error equals nothing.

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#193)

#### `fn eq(&self, other: &EncodedJson) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-EncodedJson"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#198)

### `impl Serialize for EncodedJson`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/value.rs#199)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
