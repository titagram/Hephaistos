> Laravel Rust 0.1.4 · `laravel::db::IntoColumn` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.IntoColumn.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1607)

[laravel](../index.md)::[db](index.md)

# Trait IntoColumn 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1607)

``` rust
pub trait IntoColumn {
    // Required method
    fn into_column(self) -> Expr;
}
```

A type that a query accepts where it takes a column. Strings parse as column names, and expressions pass through unchanged.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1609)

#### `fn into_column(self) -> Expr`

Convert the value into a column expression.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoColumn-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1624)

### `impl IntoColumn for &String`

<a id="method.into_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1625)

#### `fn into_column(self) -> Expr`

<a id="impl-IntoColumn-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1612)

### `impl IntoColumn for &str`

<a id="method.into_column-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1613)

#### `fn into_column(self) -> Expr`

<a id="impl-IntoColumn-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1618)

### `impl IntoColumn for String`

<a id="method.into_column-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1619)

#### `fn into_column(self) -> Expr`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoColumn-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1630)

### `impl IntoColumn for Expr`

<a id="impl-IntoColumn-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1636)

### `impl IntoColumn for Raw`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#550)

### impl\<M, T\> [IntoColumn](trait.IntoColumn.md) for [Column](../model/struct.Column.md)\<M, T\>
