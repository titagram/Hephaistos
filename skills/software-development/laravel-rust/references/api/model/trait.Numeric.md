> Laravel Rust 0.1.4 · `laravel::model::Numeric` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.Numeric.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#125)

[laravel](../index.md)::[model](index.md)

# Trait Numeric 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#125)

``` rust
pub trait Numeric {
    type Sum: Decode + Serialize + DeserializeOwned + Default + Send + 'static;
}
```

A column type that `with_sum` adds up and `with_avg` averages.

Integers, floats, and `Decimal` implement it, as do a `Newtype` over one of them and an `Option` of any of these.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#128)

#### `type Sum: Decode + Serialize + DeserializeOwned + Default + Send + 'static`

The type of the sum: an `i64` for integers, an `f64` for floats, a `Decimal` for decimals, and the wrapped type’s sum for a newtype.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Numeric-for-f32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for f32`

<a id="associatedtype.Sum-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = f64`

<a id="impl-Numeric-for-f64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for f64`

<a id="associatedtype.Sum-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = f64`

<a id="impl-Numeric-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for i8`

<a id="associatedtype.Sum-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = i64`

<a id="impl-Numeric-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for i16`

<a id="associatedtype.Sum-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = i64`

<a id="impl-Numeric-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for i32`

<a id="associatedtype.Sum-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = i64`

<a id="impl-Numeric-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for i64`

<a id="associatedtype.Sum-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = i64`

<a id="impl-Numeric-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for u8`

<a id="associatedtype.Sum-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = i64`

<a id="impl-Numeric-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for u16`

<a id="associatedtype.Sum-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = i64`

<a id="impl-Numeric-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for u32`

<a id="associatedtype.Sum-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = i64`

<a id="impl-Numeric-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for u64`

<a id="associatedtype.Sum-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = i64`

<a id="impl-Numeric-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#153)

### impl\<T\> [Numeric](trait.Numeric.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [Numeric](trait.Numeric.md),

<a id="associatedtype.Sum-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#154)

#### `type Sum = <T as Numeric>::Sum`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Numeric-for-Decimal"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

### `impl Numeric for Decimal`

<a id="associatedtype.Sum-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#157)

#### `type Sum = Decimal`
