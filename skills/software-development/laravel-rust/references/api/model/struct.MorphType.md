> Laravel Rust 0.1.4 · `laravel::model::MorphType` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.MorphType.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#78)

[laravel](../index.md)::[model](index.md)

# Struct MorphType 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#78)

``` rust
pub struct MorphType<E> { /* private fields */ }
```

The value of a polymorphic relation’s type column, such as `commentable_type`.

The value is the morph name of one of the models that the `#[morph]` enum `E` lists. A model’s morph name defaults to its struct’s name in snake case, such as `blog_post` for `BlogPost`. `#[model(morph = "..")]` sets a different one. When a query reads a name that no variant of `E` has, the query fails, so the column never holds a model that the enum doesn’t list.

``` rust
let comments = Comment::query()
    .filter(Comment::commentable_type.eq(MorphType::of::<Post>()))
    .get()
    .await?;

assert!(comments.iter().all(|comment| comment.commentable_type.is::<Post>()));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#83)

### impl\<E\> [MorphType](struct.MorphType.md)\<E\>

<a id="method.of"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#93)

#### `pub const fn of<N>() -> MorphType<E>`

where N: [Model](trait.Model.md), E: Variant\<N\>,

Returns the morph type of `N`.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#102)

#### `pub const fn name(self) -> &'static str`

Returns the morph name, such as `post`.

<a id="method.is"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#108)

#### `pub fn is<N>(self) -> bool`

where N: [Model](trait.Model.md), E: Variant\<N\>,

Returns whether this is the morph name of `N`.

<a id="impl-MorphType%3CE%3E-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#116)

### impl\<E\> [MorphType](struct.MorphType.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.parse"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#119)

#### `pub fn parse(name: &str) -> Option<MorphType<E>>`

Returns the morph type for `name`, or `None` when `E` lists no model with that name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#127)

### impl\<E\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [MorphType](struct.MorphType.md)\<E\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#128)

#### `fn clone(&self) -> MorphType<E>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#133)

### impl\<E\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [MorphType](struct.MorphType.md)\<E\>

<a id="impl-Debug-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#149)

### impl\<E\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [MorphType](struct.MorphType.md)\<E\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#150)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Decode-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#191)

### impl\<E\> [Decode](../db/trait.Decode.md) for [MorphType](struct.MorphType.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.decode"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#192)

#### `fn decode(row: &AnyRow, index: usize) -> Result<MorphType<E>, Error>`

Decode the column at the zero-based position `index`. [Read more](../db/trait.Decode.md#tymethod.decode)

<a id="associatedconstant.NULLABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#324)

#### `const NULLABLE: bool = false`

Whether SQL NULL decodes into this type, as it does into `Option<T>`. When `false`, `AnyRow::try_get` fails on NULL without calling [`Decode::decode`](../db/trait.Decode.md#tymethod.decode "associated function laravel::db::Decode::decode").

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#167)

### impl\<'de, E\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [MorphType](struct.MorphType.md)\<E\>

where E: [Morph](trait.Morph.md),

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#168)

#### `fn deserialize<D>( deserializer: D, ) -> Result<MorphType<E>, <D as Deserializer<'de>>::Error>`

where D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Display-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#155)

### impl\<E\> [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html) for [MorphType](struct.MorphType.md)\<E\>

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#156)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#141)

### impl\<E\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [MorphType](struct.MorphType.md)\<E\>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#210)

### impl\<E\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&[MorphType](struct.MorphType.md)\<E\>\> for [Value](../db/enum.Value.md)\<'\_\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#211)

#### `fn from(value: &&MorphType<E>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#204)

### impl\<E\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&[MorphType](struct.MorphType.md)\<E\>\> for [Value](../db/enum.Value.md)\<'\_\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#205)

#### `fn from(value: &MorphType<E>) -> Value<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#198)

### impl\<E\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[MorphType](struct.MorphType.md)\<E\>\> for [Value](../db/enum.Value.md)\<'\_\>

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#199)

#### `fn from(value: MorphType<E>) -> Value<'_>`

Converts to this type from the input type.

<a id="impl-Hash-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#143)

### impl\<E\> [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html) for [MorphType](struct.MorphType.md)\<E\>

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#144)

#### `fn hash<H>(&self, state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-Nullable-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#216)

### impl\<E\> [Nullable](../db/trait.Nullable.md) for [MorphType](struct.MorphType.md)\<E\>

<a id="method.null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#217)

#### `fn null() -> Value<'static>`

SQL NULL with this type’s encoding.

<a id="impl-PartialEq-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#135)

### impl\<E\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [MorphType](struct.MorphType.md)\<E\>

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#136)

#### `fn eq(&self, other: &MorphType<E>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-MorphType%3CE%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#161)

### impl\<E\> [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) for [MorphType](struct.MorphType.md)\<E\>

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#162)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
