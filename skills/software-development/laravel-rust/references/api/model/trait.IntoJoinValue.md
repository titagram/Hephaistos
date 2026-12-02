> Laravel Rust 0.1.4 · `laravel::model::IntoJoinValue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.IntoJoinValue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#476)

[laravel](../index.md)::[model](index.md)

# Trait IntoJoinValue 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#476)

``` rust
pub trait IntoJoinValue<T> { }
```

A value for a join row’s column of type `T`, which `joined!` accepts.

Every column accepts a `T` or a reference to one. A `String` column also accepts a `&str`, and a `Timestamp` column also accepts a `ZonedDateTime`. An `Option` column accepts any of these, or `None`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoJoinValue%3COption%3CString%3E%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#511)

### `impl IntoJoinValue<Option<String>> for &str`

<a id="impl-IntoJoinValue%3CString%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#505)

### `impl IntoJoinValue<String> for &str`

<a id="impl-IntoJoinValue%3COption%3CT%3E%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#499)

### impl\<T\> [IntoJoinValue](trait.IntoJoinValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [IntoExpr](../db/trait.IntoExpr.md) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="impl-IntoJoinValue%3CT%3E-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#487)

### impl\<T\> [IntoJoinValue](trait.IntoJoinValue.md)\<T\> for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [IntoExpr](../db/trait.IntoExpr.md) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoJoinValue%3COption%3CTimestamp%3E%3E-for-%26ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#535)

### `impl IntoJoinValue<Option<Timestamp>> for &ZonedDateTime`

<a id="impl-IntoJoinValue%3COption%3CTimestamp%3E%3E-for-ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#529)

### `impl IntoJoinValue<Option<Timestamp>> for ZonedDateTime`

<a id="impl-IntoJoinValue%3CTimestamp%3E-for-%26ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#523)

### `impl IntoJoinValue<Timestamp> for &ZonedDateTime`

<a id="impl-IntoJoinValue%3CTimestamp%3E-for-ZonedDateTime"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#517)

### `impl IntoJoinValue<Timestamp> for ZonedDateTime`

<a id="impl-IntoJoinValue%3COption%3CT%3E%3E-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#493)

### impl\<T\> [IntoJoinValue](trait.IntoJoinValue.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for T

where T: [IntoExpr](../db/trait.IntoExpr.md),

<a id="impl-IntoJoinValue%3CT%3E-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#481)

### impl\<T\> [IntoJoinValue](trait.IntoJoinValue.md)\<T\> for T

where T: [IntoExpr](../db/trait.IntoExpr.md),
