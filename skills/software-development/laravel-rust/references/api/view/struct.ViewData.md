> Laravel Rust 0.1.4 · `laravel::view::ViewData` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.ViewData.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#325)

[laravel](../index.md)::[view](index.md)

# Struct ViewData 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#325)

``` rust
pub struct ViewData { /* private fields */ }
```

A view’s data: a map of names to values, each serialized to JSON when it is added. Rendering the view reports any value that couldn’t be serialized.

Build it with \[`data!`\], or from any `Serialize` value that serializes to a map, such as a struct.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ViewData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#330)

### `impl ViewData`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#333)

#### `pub fn new() -> ViewData`

Creates empty view data.

<a id="method.insert"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#338)

#### `pub fn insert(&mut self, name: impl Into<String>, value: impl Serialize)`

Adds a value under a name, replacing any value with the same name.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#357)

#### `pub fn get(&self, name: &str) -> Option<&Value>`

The serialized value under `name`, or `None` when there’s no value or the value failed to serialize.

<a id="method.iter"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#362)

#### `pub fn iter(&self) -> impl Iterator<Item = (&str, &Value)>`

The names and values, in insertion order.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#368)

#### `pub fn is_empty(&self) -> bool`

Whether the data is empty.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ViewData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#324)

### `impl Clone for ViewData`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#324)

#### `fn clone(&self) -> ViewData`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ViewData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#324)

### `impl Debug for ViewData`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#324)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-ViewData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#324)

### `impl Default for ViewData`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#324)

#### `fn default() -> ViewData`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Serialize-for-ViewData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#381)

### `impl Serialize for ViewData`

View data can nest, as in `data! { orders => [data! { total => 5 }] }`. A value that couldn’t be serialized fails the serialization.

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#382)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
