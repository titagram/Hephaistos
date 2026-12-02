> Laravel Rust 0.1.4 · `laravel::db::IntoExpr` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.IntoExpr.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1556)

[laravel](../index.md)::[db](index.md)

# Trait IntoExpr 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1556)

``` rust
pub trait IntoExpr {
    // Required method
    fn into_expr(self) -> Expr;
}
```

A type that a query accepts where it takes a value. Strings, numbers, and other values become bound parameters. Expressions, raw SQL, conditions, and queries pass through unchanged.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1558)

#### `fn into_expr(self) -> Expr`

Convert the value into an expression.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoExpr-for-Option%3CExpr%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1587)

### `impl IntoExpr for Option<Expr>`

`None` writes SQL `null`, so an optional expression such as `embedding.map(db::vector)` writes either the expression or NULL.

<a id="method.into_expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1588)

#### `fn into_expr(self) -> Expr`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoExpr-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1579)

### `impl IntoExpr for Condition`

<a id="impl-IntoExpr-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1567)

### `impl IntoExpr for Expr`

<a id="impl-IntoExpr-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1573)

### `impl IntoExpr for Raw`

<a id="impl-IntoExpr-for-RelationCount"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#104)

### `impl IntoExpr for RelationCount`

<a id="impl-IntoExpr-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1561)

### impl\<'a, T\> [IntoExpr](trait.IntoExpr.md) for T

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Value](enum.Value.md)\<'a\>\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#544)

### impl\<M, T\> [IntoExpr](trait.IntoExpr.md) for [Column](../model/struct.Column.md)\<M, T\>

<a id="impl-IntoExpr-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1594)

### impl\<M\> [IntoExpr](trait.IntoExpr.md) for [Builder](struct.Builder.md)\<M\>

A query in a value position becomes a subquery that returns one value.
