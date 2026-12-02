> Laravel Rust 0.1.4 · `laravel::model::MorphKey` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.MorphKey.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1294)

[laravel](../index.md)::[model](index.md)

# Struct MorphKey 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1294)

``` rust
pub struct MorphKey<E>where
    E: Morph,{ /* private fields */ }
```

The type and key of the model that a join table’s row links, such as a `taggables` row’s `taggable_type` and `taggable_id`.

A [`#[join_row]`](crate::model::join_row) field of this type names the pair of columns that `#[morph_to_many]` and `#[morphed_by_many]` relations read:

``` rust
use laravel::model::{MorphKey, MorphToMany, MorphType, MorphedByMany, join_row, model, morph};

#[morph]
pub enum Taggable {
    Post(Post),
    Video(Video),
}

#[join_row(table = "taggables")]
pub struct Tagging {
    pub taggable: MorphKey<Taggable>,
}

#[model]
pub struct Post {
    pub id: i64,
    #[morph_to_many(Tagging::taggable)]
    pub tags: MorphToMany<Tag>,
}

#[model]
pub struct Video {
    pub id: i64,
    #[morph_to_many(Tagging::taggable)]
    pub tags: MorphToMany<Tag, Tagging>,
}

#[model]
pub struct Tag {
    pub id: i64,
    #[morphed_by_many(Tagging::taggable)]
    pub posts: MorphedByMany<Post>,
    #[morphed_by_many(Tagging::taggable)]
    pub videos: MorphedByMany<Video>,
}
```

The field reads the columns named after it, such as `taggable_type` and `taggable_id`. The relations write both columns themselves, so `joined!` and the values builder have no setter for the field.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MorphKey%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1299)

### impl\<E\> [MorphKey](struct.MorphKey.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.morph"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1302)

#### `pub const fn morph(&self) -> MorphType<E>`

Returns the morph name of the model the row links, such as `post`.

<a id="method.key"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1308)

#### `pub const fn key(&self) -> &<E as Morph>::Key`

Returns the key of the model the row links.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MorphKey%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1322)

### impl\<E\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [MorphKey](struct.MorphKey.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1323)

#### `fn clone(&self) -> MorphKey<E>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-MorphKey%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1337)

### impl\<E\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [MorphKey](struct.MorphKey.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1338)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1369)

### impl\<'de, E\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [MorphKey](struct.MorphKey.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1370)

#### `fn deserialize<D>( deserializer: D, ) -> Result<MorphKey<E>, <D as Deserializer<'de>>::Error>`

where D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-PartialEq-for-MorphKey%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1331)

### impl\<E\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [MorphKey](struct.MorphKey.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1332)

#### `fn eq(&self, other: &MorphKey<E>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-MorphKey%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1359)

### impl\<E\> [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) for [MorphKey](struct.MorphKey.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#1360)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
