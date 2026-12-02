> Laravel Rust 0.1.4 · `laravel::db::InOrderOfColumn` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.InOrderOfColumn.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1665)

[laravel](../index.md)::[db](index.md)

# Trait InOrderOfColumn 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1665)

``` rust
pub trait InOrderOfColumn<V> { }
```

A column that [`Builder::in_order_of`](struct.Builder.md#method.in_order_of "method laravel::db::Builder::in_order_of") orders by, for values of type `V`.

A column name or an expression accepts values of any type. A model column accepts only values of its own type, as its comparisons do.

``` rust
let issues = Issue::query().in_order_of(Issue::status, ["open", "closed"]);
```

A value of another type doesn’t compile:

[ⓘ](trait.InOrderOfColumn.md)

``` rust
let issues = Issue::query().in_order_of(Issue::id, ["open", "closed"]);
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-InOrderOfColumn%3CV%3E-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1680)

### impl\<V\> [InOrderOfColumn](trait.InOrderOfColumn.md)\<V\> for &[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

<a id="impl-InOrderOfColumn%3CV%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1680)

### impl\<V\> [InOrderOfColumn](trait.InOrderOfColumn.md)\<V\> for &[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)

<a id="impl-InOrderOfColumn%3CV%3E-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1680)

### impl\<V\> [InOrderOfColumn](trait.InOrderOfColumn.md)\<V\> for [String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#556)

### impl\<M, T, V\> [InOrderOfColumn](trait.InOrderOfColumn.md)\<V\> for [Column](../model/struct.Column.md)\<M, T\>

where V: [ComparableTo](../model/trait.ComparableTo.md)\<T\>,

<a id="impl-InOrderOfColumn%3CV%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1680)

### impl\<V\> [InOrderOfColumn](trait.InOrderOfColumn.md)\<V\> for [Expr](struct.Expr.md)

<a id="impl-InOrderOfColumn%3CV%3E-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1680)

### impl\<V\> [InOrderOfColumn](trait.InOrderOfColumn.md)\<V\> for [Raw](struct.Raw.md)
