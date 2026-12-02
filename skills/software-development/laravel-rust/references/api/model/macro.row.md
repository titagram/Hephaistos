> Laravel Rust 0.1.4 · `laravel::model::row` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/macro.row.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#95)

[laravel](../index.md)::[model](index.md)

# Macro row 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#95)

``` rust
row!() { /* proc-macro */ }
```

Writes a row of a model for its `insert` and `upsert`.

The macro accepts the fields of [`create!`](macro.create.md "macro laravel::model::create"): the columns, `user: &user` for an existing `#[belongs_to]` parent, and `..input` to fill from a [`Fill`](trait.Fill.md "trait laravel::model::Fill") struct. A list, `row!([Post { .. }, ..])`, returns an array of rows.

``` rust
use laravel::model::row;

Post::insert(row!([
    Post { slug: "hello", title: "Hello", user: &user },
    Post { slug: "again", title: "Again", user: &user },
]))
.await?;

Post::upsert(
    [row!(Post { slug: "hello", title: "Hello, world", user: &user })],
    [Post::slug],
    [Post::title],
)
.await?;
```

`insert` and `upsert` run no hooks and create no related models, so they don’t accept `create!`, and a related model’s struct literal in `row!` is a compile error. Leaving out a required column is also a compile error, unless the fields end with `..input`. The method checks a fill struct’s row before the statement runs.

[ⓘ](macro.row.md)

``` rust
Post::insert([create!(Post { title: "Hello" })]).await?;
```

[ⓘ](macro.row.md)

``` rust
Post::insert([row!(Post { body: "No title" })]).await?;
```

[ⓘ](macro.row.md)

``` rust
Post::insert([row!(Post { title: "Hello", user: User { name: "Taylor" } })]).await?;
```
