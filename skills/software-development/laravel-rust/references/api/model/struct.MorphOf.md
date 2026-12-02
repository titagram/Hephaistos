> Laravel Rust 0.1.4 · `laravel::model::MorphOf` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.MorphOf.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#751)

[laravel](../index.md)::[model](index.md)

# Struct MorphOf 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#751)

``` rust
pub struct MorphOf<K, N>(/* private fields */);
```

A `#[morph_to]` relation narrowed to an `N`, such as `Comment::commentable.of::<Post>()`.

`has`, `has_where`, `doesnt_have`, and `doesnt_have_where` accept it. `doesnt_have` keeps the rows whose type column names `N` and whose `N` no longer exists.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#761)

### impl\<K, N\> [MorphOf](struct.MorphOf.md)\<K, N\>

where K: MorphField, N: [Model](trait.Model.md),

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#764)

#### `pub fn exists(self) -> Condition`

Returns the condition that the relation refers to an existing `N`.

<a id="method.exists_where"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#770)

#### `pub fn exists_where(self, condition: impl IntoCondition) -> Condition`

Returns the condition that the relation refers to an `N` that meets `condition`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#753)

### impl\<K, N\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [MorphOf](struct.MorphOf.md)\<K, N\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#754)

#### `fn clone(&self) -> MorphOf<K, N>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#759)

### impl\<K, N\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [MorphOf](struct.MorphOf.md)\<K, N\>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1213)

### impl\<K, N\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [MorphOf](struct.MorphOf.md)\<K, N\>

where K: MorphField, N: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1214)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#775)

### impl\<K, N\> [IntoHas](trait.IntoHas.md)\<\<K as MorphField\>::Parent\> for [MorphOf](struct.MorphOf.md)\<K, N\>

where K: MorphField, N: [Model](trait.Model.md), \<K as MorphField\>::Enum: Variant\<N\>,

<a id="associatedtype.Related"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#781)

#### `type Related = N`

The model that the relation returns, or the `#[morph]` enum of a `#[morph_to]` relation.
