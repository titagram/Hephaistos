> Laravel Rust 0.1.4 · `laravel::search::Document` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/struct.Document.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#260)

[laravel](../index.md)::[search](index.md)

# Struct Document 

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#260)

``` rust
#[non_exhaustive]pub struct Document {
    pub key: Value,
    pub fields: Map<String, Value>,
}
```

A model’s row as an index stores it: the key, and each marked field’s value by its column name. Times are Unix seconds, and UUIDs and ULIDs are text.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.key"></a>

[§](#structfield.key)`key: `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)

The model’s key, such as `5` or a UUID’s text.

<a id="structfield.fields"></a>

[§](#structfield.fields)`fields: `[<code>Map</code>](https://docs.rs/serde_json/1.0.151/x86_64-unknown-linux-gnu/serde_json/map/struct.Map.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)`>`

The marked fields’ values, by column name. It holds the key’s column too when the key is marked.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Document"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#258)

### `impl Clone for Document`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#258)

#### `fn clone(&self) -> Document`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Document"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#258)

### `impl Debug for Document`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#258)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-PartialEq-for-Document"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#258)

### `impl PartialEq for Document`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#258)

#### `fn eq(&self, other: &Document) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Document"></a>

[Source](https://docs.rs/crate/laravel-rust-search/0.1.4/source/src/search/index.rs#258)

### `impl StructuralPartialEq for Document`
