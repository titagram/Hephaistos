> Laravel Rust 0.1.4 · `laravel::db::IntoRows` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.IntoRows.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1284)

[laravel](../index.md)::[db](index.md)

# Trait IntoRows 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1284)

``` rust
pub trait IntoRows {
    // Required method
    fn into_rows(self) -> Vec<Values>;
}
```

One row or several rows, for [`Builder::insert`](struct.Builder.md#method.insert "method laravel::db::Builder::insert") and [`Builder::upsert`](struct.Builder.md#method.upsert "method laravel::db::Builder::upsert").

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_rows"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1286)

#### `fn into_rows(self) -> Vec<Values>`

Return the rows to insert.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoRows-for-Vec%3CValues%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1301)

### `impl IntoRows for Vec<Values>`

<a id="method.into_rows"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1302)

#### `fn into_rows(self) -> Vec<Values>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1295)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoRows](trait.IntoRows.md) for \[[Values](struct.Values.md); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

<a id="method.into_rows-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1296)

#### `fn into_rows(self) -> Vec<Values>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoRows-for-Values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1289)

### `impl IntoRows for Values`
