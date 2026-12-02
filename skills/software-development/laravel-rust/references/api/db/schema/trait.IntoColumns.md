> Laravel Rust 0.1.4 · `laravel::db::schema::IntoColumns` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/trait.IntoColumns.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1569)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Trait IntoColumns 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1569)

``` rust
pub trait IntoColumns {
    // Required method
    fn into_columns(self) -> Vec<String>;
}
```

One column name or several column names, as a string, or as an array, slice, or `Vec` of strings.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_columns"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1571)

#### `fn into_columns(self) -> Vec<String>`

Return the column names.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoColumns-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1574)

### `impl IntoColumns for &str`

<a id="method.into_columns"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1575)

#### `fn into_columns(self) -> Vec<String>`

<a id="impl-IntoColumns-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1580)

### `impl IntoColumns for String`

<a id="method.into_columns-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1581)

#### `fn into_columns(self) -> Vec<String>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1604)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoColumns](trait.IntoColumns.md) for &[[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

<a id="method.into_columns-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1605)

#### `fn into_columns(self) -> Vec<String>`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1586)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoColumns](trait.IntoColumns.md) for [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

<a id="method.into_columns-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1587)

#### `fn into_columns(self) -> Vec<String>`

<a id="impl-IntoColumns-for-%26Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1610)

### impl\<T\> [IntoColumns](trait.IntoColumns.md) for &[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

<a id="method.into_columns-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1611)

#### `fn into_columns(self) -> Vec<String>`

<a id="impl-IntoColumns-for-%26%5BT%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1598)

### impl\<T\> [IntoColumns](trait.IntoColumns.md) for &[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

<a id="method.into_columns-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1599)

#### `fn into_columns(self) -> Vec<String>`

<a id="impl-IntoColumns-for-Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1592)

### impl\<T\> [IntoColumns](trait.IntoColumns.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

<a id="method.into_columns-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1593)

#### `fn into_columns(self) -> Vec<String>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
