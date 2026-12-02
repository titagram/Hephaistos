> Laravel Rust 0.1.4 · `laravel::model::Ordered` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.Ordered.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#140)

[laravel](../index.md)::[model](index.md)

# Trait Ordered 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#140)

``` rust
pub trait Ordered {
    type Value: Decode + Serialize + DeserializeOwned + Send + 'static;
}
```

A column type that `with_max` and `with_min` pick a value from.

Numbers, text, dates, and times implement it, as do a `Newtype` over one of them and an `Option` of any of these.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Value"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#142)

#### `type Value: Decode + Serialize + DeserializeOwned + Send + 'static`

The column’s type, without its `Option`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Ordered-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for String`

<a id="associatedtype.Value-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = String`

<a id="impl-Ordered-for-f32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for f32`

<a id="associatedtype.Value-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = f32`

<a id="impl-Ordered-for-f64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for f64`

<a id="associatedtype.Value-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = f64`

<a id="impl-Ordered-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for i8`

<a id="associatedtype.Value-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = i8`

<a id="impl-Ordered-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for i16`

<a id="associatedtype.Value-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = i16`

<a id="impl-Ordered-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for i32`

<a id="associatedtype.Value-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = i32`

<a id="impl-Ordered-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for i64`

<a id="associatedtype.Value-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = i64`

<a id="impl-Ordered-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for u8`

<a id="associatedtype.Value-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = u8`

<a id="impl-Ordered-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for u16`

<a id="associatedtype.Value-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = u16`

<a id="impl-Ordered-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for u32`

<a id="associatedtype.Value-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = u32`

<a id="impl-Ordered-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for u64`

<a id="associatedtype.Value-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = u64`

<a id="impl-Ordered-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#179)

### impl\<T\> [Ordered](trait.Ordered.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [Ordered](trait.Ordered.md),

<a id="associatedtype.Value-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#180)

#### `type Value = <T as Ordered>::Value`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Ordered-for-Date"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for Date`

<a id="associatedtype.Value-13"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = Date`

<a id="impl-Ordered-for-DateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for DateTime`

<a id="associatedtype.Value-14"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = DateTime`

<a id="impl-Ordered-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for Decimal`

<a id="associatedtype.Value-15"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = Decimal`

<a id="impl-Ordered-for-Time"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for Time`

<a id="associatedtype.Value-16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = Time`

<a id="impl-Ordered-for-Timestamp"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

### `impl Ordered for Timestamp`

<a id="associatedtype.Value-17"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#183)

#### `type Value = Timestamp`
