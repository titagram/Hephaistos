> Laravel Rust 0.1.4 · `laravel::search::Index` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#14)

[laravel](../index.md)::[search](index.md)

# Struct Index 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#14)

``` rust
pub struct Index {
    pub name: String,
    pub model: &'static str,
    pub key: &'static str,
    pub key_kind: Kind,
    pub fields: &'static [Field],
    pub dimensions: Option<u32>,
}
```

A searchable model’s index: its name, its key, and its marked fields, which every engine reads to build its settings.

<a id="fields"></a>

## Fields

<a id="structfield.name"></a>

[§](#structfield.name)`name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The index’s name, with the configured prefix, such as `posts`.

<a id="structfield.model"></a>

[§](#structfield.model)`model: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The model’s struct name, such as `Post`, for messages.

<a id="structfield.key"></a>

[§](#structfield.key)`key: &'static `[<code>str</code>](https://doc.rust-lang.org/nightly/std/primitive.str.html)

The model’s key column, which every document holds.

<a id="structfield.key_kind"></a>

[§](#structfield.key_kind)`key_kind: `[<code>Kind</code>](enum.Kind.md)

The type of the model’s key.

<a id="structfield.fields"></a>

[§](#structfield.fields)`fields: &'static [`[<code>Field</code>](struct.Field.md)`]`

The model’s fields marked `#[search(..)]`, in field order.

<a id="structfield.dimensions"></a>

[§](#structfield.dimensions)`dimensions: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>u32</code>](https://doc.rust-lang.org/nightly/std/primitive.u32.html)`>`

The dimensions of `#[model(searchable(embedding(dimensions = N)))]`, for a model whose rows the application embeds. Each document then holds the row’s embedding under [`EMBEDDING_COLUMN`](constant.EMBEDDING_COLUMN.md "constant laravel::search::EMBEDDING_COLUMN"), when the row’s text isn’t blank.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Index"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#35)

### `impl Index`

<a id="method.of"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#38)

#### `pub fn of<M>() -> Index`

where M: [Searchable](trait.Searchable.md),

The index of `M`, named with the current application’s prefix.

<a id="method.field"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#51)

#### `pub fn field(&self, name: &str) -> Option<&Field>`

The marked field named `name`.

<a id="method.optional"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#58)

#### `pub fn optional(&self, name: &str) -> bool`

Whether the field named `name` may hold no value, as an `Option` does. The key always has one.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Index"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#13)

### `impl Clone for Index`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#13)

#### `fn clone(&self) -> Index`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Index"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#13)

### `impl Debug for Index`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#13)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
