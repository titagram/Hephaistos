> Laravel Rust 0.1.4 · `laravel::model::MorphEager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.MorphEager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#813)

[laravel](../index.md)::[model](index.md)

# Struct MorphEager 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#813)

``` rust
pub struct MorphEager<K>where
    K: MorphField,{ /* private fields */ }
```

A `#[morph_to]` relation to load, with clauses and relations for the queries of its variants.

Build one with [`MorphRelation::morph_with`](trait.MorphRelation.md#method.morph_with "method laravel::model::MorphRelation::morph_with") or [`MorphRelation::query`](trait.MorphRelation.md#method.query "method laravel::model::MorphRelation::query").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MorphEager%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#819)

### impl\<K\> [MorphEager](struct.MorphEager.md)\<K\>

where K: MorphField,

<a id="method.morph_with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#829)

#### `pub fn morph_with<N, R>(self, relations: R) -> MorphEager<K>`

where N: [Model](trait.Model.md), R: [IntoEager](trait.IntoEager.md)\<N\>, \<K as MorphField\>::Enum: Variant\<N\>,

Also loads `relations` into each model of the variant that holds an `N`.

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#842)

#### `pub fn query<N>( self, clauses: impl FnOnce(Builder<N>) -> Builder<N>, ) -> MorphEager<K>`

where N: [Model](trait.Model.md), \<K as MorphField\>::Enum: Variant\<N\>,

Adds clauses to the query of the variant that holds an `N`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-MorphEager%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1223)

### impl\<K\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [MorphEager](struct.MorphEager.md)\<K\>

where K: MorphField,

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1224)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoEager%3C%3CK+as+MorphField%3E::Parent%3E-for-MorphEager%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#916)

### impl\<K\> [IntoEager](trait.IntoEager.md)\<\<K as MorphField\>::Parent\> for [MorphEager](struct.MorphEager.md)\<K\>

where K: MorphField,
