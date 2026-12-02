> Laravel Rust 0.1.4 · `laravel::feature::Feature` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/trait.Feature.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#166)

[laravel](../index.md)::[feature](index.md)

# Trait Feature 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#166)

``` rust
pub trait Feature:
    Copy
    + Send
    + Sync
    + 'static {
    type Scope: HasFeatures;
    type Value: Value;

    const NAME: &'static str;
}
```

A feature flag, which [`#[flag]`](attr.flag.md "attr laravel::feature::flag") implements for the unit struct it makes from a function.

Don’t implement this trait yourself, because its hidden methods belong to the attribute.

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#168)

#### `const NAME: &'static str`

The stored name, which is the function’s name unless `#[flag(name = "..")]` sets another.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Scope"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#172)

#### `type Scope: HasFeatures`

The type the feature is checked for: the type the function borrows, or [`Global`](struct.Global.md "struct laravel::feature::Global") when the function takes no scope.

<a id="associatedtype.Value"></a>

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/mod.rs#175)

#### `type Value: Value`

The type the feature resolves to: `bool`, or `Option<T>` for a rich value.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
