> Laravel Rust 0.1.4 · `laravel::db::OrderColumn` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.OrderColumn.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1712)

[laravel](../index.md)::[db](index.md)

# Trait OrderColumn 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1712)

``` rust
pub trait OrderColumn<M> { }
```

A column that [`latest`](struct.Builder.md#method.latest "method laravel::db::Builder::latest") and [`oldest`](struct.Builder.md#method.oldest "method laravel::db::Builder::oldest") order by.

On a [`db::table`](fn.table.md "fn laravel::db::table") query, the column is a name or an expression, as [`order_by`](struct.Builder.md#method.order_by "method laravel::db::Builder::order_by") takes. On a model query, it is a column of the query’s model, such as `Post::created_at`. The query of a `#[belongs_to_many]` relation’s related models also accepts a column of its [`JoinRow`](../model/trait.JoinRow.md "trait laravel::model::JoinRow"), such as `Membership::created_at`.

``` rust
use laravel::db;

let events = db::table("events").latest("created_at");
let active = db::table("posts").latest(db::raw!("coalesce(updated_at, created_at)"));
let posts = Post::query().latest(Post::created_at);
```

A model query doesn’t take a column name:

[ⓘ](trait.OrderColumn.md)

``` rust
let posts = Post::query().latest("created_at");
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-OrderColumn%3C()%3E-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1727)

### `impl OrderColumn<()> for &str`

<a id="impl-OrderColumn%3C()%3E-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1727)

### `impl OrderColumn<()> for String`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-OrderColumn%3C()%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1727)

### `impl OrderColumn<()> for Expr`

<a id="impl-OrderColumn%3C()%3E-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1727)

### `impl OrderColumn<()> for Raw`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#576)

### impl\<M, C, T\> [OrderColumn](trait.OrderColumn.md)\<M\> for [Column](../model/struct.Column.md)\<C, T\>

where M: [Model](../model/trait.Model.md), C: QueryTable\<M\>, T: [Decode](trait.Decode.md),
