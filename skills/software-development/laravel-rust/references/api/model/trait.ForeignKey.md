> Laravel Rust 0.1.4 · `laravel::model::ForeignKey` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.ForeignKey.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#2298)

[laravel](../index.md)::[model](index.md)

# Trait ForeignKey 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#2298)

``` rust
pub trait ForeignKey<K> {
    // Required method
    fn key(&self) -> Option<&K>;
}
```

A foreign key field’s value, read as the key it refers to.

The value is a `K`, or an `Option<K>` that holds no key when it’s `None`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.key"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#2300)

#### `fn key(&self) -> Option<&K>`

Returns the key, or `None` when the field holds no key.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-ForeignKey%3CK%3E-for-Option%3CK%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#2316)

### impl\<K\> [ForeignKey](trait.ForeignKey.md)\<K\> for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<K\>

<a id="method.key"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#2317)

#### `fn key(&self) -> Option<&K>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-ForeignKey%3CK%3E-for-K"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/relation.rs#2306)

### impl\<K\> [ForeignKey](trait.ForeignKey.md)\<K\> for K
