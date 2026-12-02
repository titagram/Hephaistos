> Laravel Rust 0.1.4 · `laravel::db::IntoList` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.IntoList.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1736)

[laravel](../index.md)::[db](index.md)

# Trait IntoList 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1736)

``` rust
pub trait IntoList { }
```

A type that [`Expr::is_in`](struct.Expr.md#method.is_in "method laravel::db::Expr::is_in") accepts as its list, which may be a collection of values or a query.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoList-for-I"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1741)

### impl\<I\> [IntoList](trait.IntoList.md) for I

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<I as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [IntoExpr](trait.IntoExpr.md),

<a id="impl-IntoList-for-Builder%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1748)

### impl\<M\> [IntoList](trait.IntoList.md) for [Builder](struct.Builder.md)\<M\>
