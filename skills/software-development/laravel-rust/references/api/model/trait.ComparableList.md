> Laravel Rust 0.1.4 · `laravel::model::ComparableList` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/trait.ComparableList.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#672)

[laravel](../index.md)::[model](index.md)

# Trait ComparableList 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#672)

``` rust
pub trait ComparableList<T> { }
```

What a column’s [`is_in`](struct.Column.md#method.is_in "method laravel::model::Column::is_in") accepts: a list of values that the column can be [compared with](trait.ComparableTo.md "trait laravel::model::ComparableTo"), or a `db::table` query that selects one column.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-ComparableList%3CT%3E-for-I"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#677)

### impl\<T, I\> [ComparableList](trait.ComparableList.md)\<T\> for I

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<I as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [ComparableTo](trait.ComparableTo.md)\<T\>,

<a id="impl-ComparableList%3CT%3E-for-Builder"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#684)

### impl\<T\> [ComparableList](trait.ComparableList.md)\<T\> for [Builder](../db/struct.Builder.md)
