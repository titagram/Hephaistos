> Laravel Rust 0.1.4 · `laravel::db::IntoCondition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.IntoCondition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1412)

[laravel](../index.md)::[db](index.md)

# Trait IntoCondition 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1412)

``` rust
pub trait IntoCondition {
    // Required method
    fn into_condition(self) -> Option<Condition>;
}
```

A type that `filter`, `having`, [`any`](fn.any.md "fn laravel::db::any"), and [`all`](fn.all.md "fn laravel::db::all") accept. It may be a condition, a boolean expression, raw SQL, or an `Option` of one of these. A `None` adds no condition, so optional filters need no branching.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1414)

#### `fn into_condition(self) -> Option<Condition>`

Return the condition, or `None` when there is no condition to add.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoCondition-for-Option%3CC%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1435)

### impl\<C\> [IntoCondition](trait.IntoCondition.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<C\>

where C: [IntoCondition](trait.IntoCondition.md),

<a id="method.into_condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1436)

#### `fn into_condition(self) -> Option<Condition>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoCondition-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1417)

### `impl IntoCondition for Condition`

<a id="impl-IntoCondition-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1423)

### `impl IntoCondition for Expr`

<a id="impl-IntoCondition-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1429)

### `impl IntoCondition for Raw`

<a id="impl-IntoCondition-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#276)

### `impl IntoCondition for Search`
