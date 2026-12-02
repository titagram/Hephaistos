> Laravel Rust 0.1.4 · `laravel::feature::OptionalFeatures` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/trait.OptionalFeatures.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#494)

[laravel](../index.md)::[feature](index.md)

# Trait OptionalFeatures 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#494)

``` rust
pub trait OptionalFeatures<S>where
    S: HasFeatures,{
    // Required method
    fn features(&self) -> Features<'_, S>;
}
```

Check and change features on an `Option<S>` or `Option<&S>`, treating `None` as a guest.

The prelude imports this trait, so `user.features()` works on `Option<User>` and `Option<&User>` without an extra import:

``` rust
let banner = user.features().active(holiday_banner).await?;
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.features"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#496)

#### `fn features(&self) -> Features<'_, S>`

Check and change features for the scope, or for a guest when `None`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-OptionalFeatures%3CS%3E-for-Option%3C%26S%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#505)

### impl\<S\> [OptionalFeatures](trait.OptionalFeatures.md)\<S\> for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<[&amp;S](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\>

where S: [HasFeatures](trait.HasFeatures.md),

<a id="method.features"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#506)

#### `fn features(&self) -> Features<'_, S>`

<a id="impl-OptionalFeatures%3CS%3E-for-Option%3CS%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#499)

### impl\<S\> [OptionalFeatures](trait.OptionalFeatures.md)\<S\> for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<S\>

where S: [HasFeatures](trait.HasFeatures.md),

<a id="method.features-1"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#500)

#### `fn features(&self) -> Features<'_, S>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
