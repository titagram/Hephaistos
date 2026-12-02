> Laravel Rust 0.1.4 · `laravel::model::Morph` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.Morph.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#34)

[laravel](../index.md)::[model](index.md)

# Trait Morph 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#34)

``` rust
pub trait Morph:
    Sized
    + Clone
    + Debug
    + Serialize
    + Send
    + Sync
    + 'static {
    type Key: ModelKey;

    // Required methods
    fn morph(&self) -> MorphType<Self>;
    fn key(&self) -> &Self::Key;
}
```

An enum of the models that a `#[morph_to]` relation may hold, such as the posts and videos that a comment belongs to.

[`#[morph]`](crate::model::morph) implements this trait. The enum is the relation’s morph map. A `MorphType` column only reads the morph names of the enum’s variants, and each variant holds a model whose key has the enum’s key type.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Key"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#36)

#### `type Key: ModelKey`

The key type that every variant’s model shares.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.morph"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#42)

#### `fn morph(&self) -> MorphType<Self>`

Returns the morph name of the model this value holds, such as `post`.

<a id="tymethod.key"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/morph.rs#45)

#### `fn key(&self) -> &Self::Key`

Returns the key of the model this value holds.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
