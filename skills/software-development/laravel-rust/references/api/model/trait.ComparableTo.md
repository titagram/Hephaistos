> Laravel Rust 0.1.4 · `laravel::model::ComparableTo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.ComparableTo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#612)

[laravel](../index.md)::[model](index.md)

# Trait ComparableTo 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#612)

``` rust
pub trait ComparableTo<T>: IntoExpr { }
```

A value that a column of type `T` can be compared with.

Every column compares with a `T`, a reference to a `T`, another column of type `T`, or a `db::table` query that selects one column. A column of `Option<T>` also compares with a `T` and with `None`. Text columns accept `&str`, integer columns accept any integer type, and `Timestamp` columns accept a `ZonedDateTime`, such as `laravel::now()`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-ComparableTo%3COption%3CString%3E%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#659)

### `impl ComparableTo<Option<String>> for &str`

<a id="impl-ComparableTo%3COption%3Cf32%3E%3E-for-f64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#745)

### `impl ComparableTo<Option<f32>> for f64`

<a id="impl-ComparableTo%3COption%3Cf64%3E%3E-for-f32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#751)

### `impl ComparableTo<Option<f64>> for f32`

<a id="impl-ComparableTo%3COption%3Ci16%3E%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i16>> for i8`

<a id="impl-ComparableTo%3COption%3Ci16%3E%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i16>> for i32`

<a id="impl-ComparableTo%3COption%3Ci16%3E%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i16>> for i64`

<a id="impl-ComparableTo%3COption%3Ci16%3E%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i16>> for u8`

<a id="impl-ComparableTo%3COption%3Ci16%3E%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i16>> for u16`

<a id="impl-ComparableTo%3COption%3Ci16%3E%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i16>> for u32`

<a id="impl-ComparableTo%3COption%3Ci16%3E%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i16>> for u64`

<a id="impl-ComparableTo%3COption%3Ci32%3E%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i32>> for i8`

<a id="impl-ComparableTo%3COption%3Ci32%3E%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i32>> for i16`

<a id="impl-ComparableTo%3COption%3Ci32%3E%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i32>> for i64`

<a id="impl-ComparableTo%3COption%3Ci32%3E%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i32>> for u8`

<a id="impl-ComparableTo%3COption%3Ci32%3E%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i32>> for u16`

<a id="impl-ComparableTo%3COption%3Ci32%3E%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i32>> for u32`

<a id="impl-ComparableTo%3COption%3Ci32%3E%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i32>> for u64`

<a id="impl-ComparableTo%3COption%3Ci64%3E%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i64>> for i8`

<a id="impl-ComparableTo%3COption%3Ci64%3E%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i64>> for i16`

<a id="impl-ComparableTo%3COption%3Ci64%3E%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i64>> for i32`

<a id="impl-ComparableTo%3COption%3Ci64%3E%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i64>> for u8`

<a id="impl-ComparableTo%3COption%3Ci64%3E%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i64>> for u16`

<a id="impl-ComparableTo%3COption%3Ci64%3E%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i64>> for u32`

<a id="impl-ComparableTo%3COption%3Ci64%3E%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<i64>> for u64`

<a id="impl-ComparableTo%3COption%3Cu16%3E%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u16>> for i8`

<a id="impl-ComparableTo%3COption%3Cu16%3E%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u16>> for i16`

<a id="impl-ComparableTo%3COption%3Cu16%3E%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u16>> for i32`

<a id="impl-ComparableTo%3COption%3Cu16%3E%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u16>> for i64`

<a id="impl-ComparableTo%3COption%3Cu16%3E%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u16>> for u8`

<a id="impl-ComparableTo%3COption%3Cu16%3E%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u16>> for u32`

<a id="impl-ComparableTo%3COption%3Cu16%3E%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u16>> for u64`

<a id="impl-ComparableTo%3COption%3Cu32%3E%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u32>> for i8`

<a id="impl-ComparableTo%3COption%3Cu32%3E%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u32>> for i16`

<a id="impl-ComparableTo%3COption%3Cu32%3E%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u32>> for i32`

<a id="impl-ComparableTo%3COption%3Cu32%3E%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u32>> for i64`

<a id="impl-ComparableTo%3COption%3Cu32%3E%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u32>> for u8`

<a id="impl-ComparableTo%3COption%3Cu32%3E%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u32>> for u16`

<a id="impl-ComparableTo%3COption%3Cu32%3E%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u32>> for u64`

<a id="impl-ComparableTo%3COption%3Cu64%3E%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u64>> for i8`

<a id="impl-ComparableTo%3COption%3Cu64%3E%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u64>> for i16`

<a id="impl-ComparableTo%3COption%3Cu64%3E%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u64>> for i32`

<a id="impl-ComparableTo%3COption%3Cu64%3E%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u64>> for i64`

<a id="impl-ComparableTo%3COption%3Cu64%3E%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u64>> for u8`

<a id="impl-ComparableTo%3COption%3Cu64%3E%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u64>> for u16`

<a id="impl-ComparableTo%3COption%3Cu64%3E%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<Option<u64>> for u32`

<a id="impl-ComparableTo%3CString%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#653)

### `impl ComparableTo<String> for &str`

<a id="impl-ComparableTo%3Cf32%3E-for-f64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#744)

### `impl ComparableTo<f32> for f64`

<a id="impl-ComparableTo%3Cf64%3E-for-f32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#746)

### `impl ComparableTo<f64> for f32`

<a id="impl-ComparableTo%3Ci16%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i16> for i8`

<a id="impl-ComparableTo%3Ci16%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i16> for i32`

<a id="impl-ComparableTo%3Ci16%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i16> for i64`

<a id="impl-ComparableTo%3Ci16%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i16> for u8`

<a id="impl-ComparableTo%3Ci16%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i16> for u16`

<a id="impl-ComparableTo%3Ci16%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i16> for u32`

<a id="impl-ComparableTo%3Ci16%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i16> for u64`

<a id="impl-ComparableTo%3Ci32%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i32> for i8`

<a id="impl-ComparableTo%3Ci32%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i32> for i16`

<a id="impl-ComparableTo%3Ci32%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i32> for i64`

<a id="impl-ComparableTo%3Ci32%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i32> for u8`

<a id="impl-ComparableTo%3Ci32%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i32> for u16`

<a id="impl-ComparableTo%3Ci32%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i32> for u32`

<a id="impl-ComparableTo%3Ci32%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i32> for u64`

<a id="impl-ComparableTo%3Ci64%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i64> for i8`

<a id="impl-ComparableTo%3Ci64%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i64> for i16`

<a id="impl-ComparableTo%3Ci64%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i64> for i32`

<a id="impl-ComparableTo%3Ci64%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i64> for u8`

<a id="impl-ComparableTo%3Ci64%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i64> for u16`

<a id="impl-ComparableTo%3Ci64%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i64> for u32`

<a id="impl-ComparableTo%3Ci64%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<i64> for u64`

<a id="impl-ComparableTo%3Cu16%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u16> for i8`

<a id="impl-ComparableTo%3Cu16%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u16> for i16`

<a id="impl-ComparableTo%3Cu16%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u16> for i32`

<a id="impl-ComparableTo%3Cu16%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u16> for i64`

<a id="impl-ComparableTo%3Cu16%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u16> for u8`

<a id="impl-ComparableTo%3Cu16%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u16> for u32`

<a id="impl-ComparableTo%3Cu16%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u16> for u64`

<a id="impl-ComparableTo%3Cu32%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u32> for i8`

<a id="impl-ComparableTo%3Cu32%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u32> for i16`

<a id="impl-ComparableTo%3Cu32%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u32> for i32`

<a id="impl-ComparableTo%3Cu32%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u32> for i64`

<a id="impl-ComparableTo%3Cu32%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u32> for u8`

<a id="impl-ComparableTo%3Cu32%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u32> for u16`

<a id="impl-ComparableTo%3Cu32%3E-for-u64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u32> for u64`

<a id="impl-ComparableTo%3Cu64%3E-for-i8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u64> for i8`

<a id="impl-ComparableTo%3Cu64%3E-for-i16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u64> for i16`

<a id="impl-ComparableTo%3Cu64%3E-for-i32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u64> for i32`

<a id="impl-ComparableTo%3Cu64%3E-for-i64"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u64> for i64`

<a id="impl-ComparableTo%3Cu64%3E-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u64> for u8`

<a id="impl-ComparableTo%3Cu64%3E-for-u16"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u64> for u16`

<a id="impl-ComparableTo%3Cu64%3E-for-u32"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#735)

### `impl ComparableTo<u64> for u32`

<a id="impl-ComparableTo%3COption%3CT%3E%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#644)

### impl\<'a, T\> [ComparableTo](trait.ComparableTo.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [IntoExpr](../db/trait.IntoExpr.md),

<a id="impl-ComparableTo%3CT%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#629)

### impl\<'a, T\> [ComparableTo](trait.ComparableTo.md)\<T\> for [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [IntoExpr](../db/trait.IntoExpr.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-ComparableTo%3COption%3CTimestamp%3E%3E-for-%26ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#708)

### `impl ComparableTo<Option<Timestamp>> for &ZonedDateTime`

<a id="impl-ComparableTo%3COption%3CTimestamp%3E%3E-for-ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#708)

### `impl ComparableTo<Option<Timestamp>> for ZonedDateTime`

<a id="impl-ComparableTo%3CTimestamp%3E-for-%26ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#708)

### `impl ComparableTo<Timestamp> for &ZonedDateTime`

<a id="impl-ComparableTo%3CTimestamp%3E-for-ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#708)

### `impl ComparableTo<Timestamp> for ZonedDateTime`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#716)

### impl\<N, T\> [ComparableTo](trait.ComparableTo.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [Column](struct.Column.md)\<N, T\>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#718)

### impl\<N, T\> [ComparableTo](trait.ComparableTo.md)\<T\> for [Column](struct.Column.md)\<N, [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#710)

### impl\<N, T\> [ComparableTo](trait.ComparableTo.md)\<T\> for [Column](struct.Column.md)\<N, T\>

<a id="impl-ComparableTo%3COption%3CT%3E%3E-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#638)

### impl\<T\> [ComparableTo](trait.ComparableTo.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for T

where T: [IntoExpr](../db/trait.IntoExpr.md) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Decode](../db/trait.Decode.md),

<a id="impl-ComparableTo%3CT%3E-for-Builder"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#714)

### impl\<T\> [ComparableTo](trait.ComparableTo.md)\<T\> for [Builder](../db/struct.Builder.md)

A `db::table` query that selects one column, as a subquery. The database, not the compiler, checks the column’s type.

<a id="impl-ComparableTo%3CT%3E-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#623)

### impl\<T\> [ComparableTo](trait.ComparableTo.md)\<T\> for T

where T: [IntoExpr](../db/trait.IntoExpr.md) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Decode](../db/trait.Decode.md),
