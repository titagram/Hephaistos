> Laravel Rust 0.1.4 · `laravel::model::JoinMorphColumns` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.JoinMorphColumns.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1392)

[laravel](../index.md)::[model](index.md)

# Struct JoinMorphColumns 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1392)

``` rust
pub struct JoinMorphColumns<K>(/* private fields */);
```

A join row’s [`MorphKey`](struct.MorphKey.md "struct laravel::model::MorphKey") field used as a value, such as `Tagging::taggable`, which `#[morph_to_many]` and `#[morphed_by_many]` name.

`#[join_row]` adds this value for each `MorphKey` field.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JoinMorphColumns%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1402)

### impl\<K\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [JoinMorphColumns](struct.JoinMorphColumns.md)\<K\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1403)

#### `fn clone(&self) -> JoinMorphColumns<K>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-JoinMorphColumns%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1408)

### impl\<K\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [JoinMorphColumns](struct.JoinMorphColumns.md)\<K\>

<a id="impl-Debug-for-JoinMorphColumns%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1410)

### impl\<K\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [JoinMorphColumns](struct.JoinMorphColumns.md)\<K\>

where K: JoinMorphField,

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1411)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
