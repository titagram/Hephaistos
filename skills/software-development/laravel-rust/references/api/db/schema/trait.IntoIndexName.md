> Laravel Rust 0.1.4 · `laravel::db::schema::IntoIndexName` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/schema/trait.IntoIndexName.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1623)

[laravel](../../index.md)::[db](../index.md)::[schema](index.md)

# Trait IntoIndexName 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1623)

``` rust
pub trait IntoIndexName { }
```

An index to drop or find. A string is the index’s name. An array or `Vec` lists the index’s columns, which give it the conventional name `{table}_{columns}_{kind}`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoIndexName-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1646)

### `impl IntoIndexName for &str`

<a id="impl-IntoIndexName-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1652)

### `impl IntoIndexName for String`

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1676)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoIndexName](trait.IntoIndexName.md) for &[[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1658)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [IntoIndexName](trait.IntoIndexName.md) for [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

<a id="impl-IntoIndexName-for-%26Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1682)

### impl\<T\> [IntoIndexName](trait.IntoIndexName.md) for &[Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

<a id="impl-IntoIndexName-for-%26%5BT%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1670)

### impl\<T\> [IntoIndexName](trait.IntoIndexName.md) for &[[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

<a id="impl-IntoIndexName-for-Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/schema/blueprint.rs#1664)

### impl\<T\> [IntoIndexName](trait.IntoIndexName.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
