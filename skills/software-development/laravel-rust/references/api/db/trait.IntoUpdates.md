> Laravel Rust 0.1.4 · `laravel::db::IntoUpdates` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/trait.IntoUpdates.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1314)

[laravel](../index.md)::[db](index.md)

# Trait IntoUpdates 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1314)

``` rust
pub trait IntoUpdates {
    // Required method
    fn into_updates(self) -> Values;
}
```

The values that [`Builder::upsert`](struct.Builder.md#method.upsert "method laravel::db::Builder::upsert") sets on a conflicting row. These are either column names, whose values it copies from the incoming row, or a [`Values`](struct.Values.md "struct laravel::db::Values") map.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_updates"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1316)

#### `fn into_updates(self) -> Values`

Return the values to set.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoUpdates-for-Vec%3C%26str%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1325)

### `impl IntoUpdates for Vec<&str>`

<a id="method.into_updates"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1326)

#### `fn into_updates(self) -> Values`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1319)

### impl\<const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoUpdates](trait.IntoUpdates.md) for \[&[str](https://doc.rust-lang.org/nightly/std/primitive.str.html); [N](https://doc.rust-lang.org/nightly/std/primitive.array.html)\]

<a id="method.into_updates-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1320)

#### `fn into_updates(self) -> Values`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoUpdates-for-Values"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/execute.rs#1333)

### `impl IntoUpdates for Values`
