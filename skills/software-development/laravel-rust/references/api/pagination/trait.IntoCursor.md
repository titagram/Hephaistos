> Laravel Rust 0.1.4 · `laravel::pagination::IntoCursor` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/pagination/trait.IntoCursor.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#380)

[laravel](../index.md)::[pagination](index.md)

# Trait IntoCursor 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#380)

``` rust
pub trait IntoCursor {
    // Required method
    fn into_cursor(self) -> Option<String>;
}
```

Owned or borrowed cursor text that [`Paginate::cursor`](struct.Paginate.md#method.cursor "method laravel::pagination::Paginate::cursor") accepts.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#382)

#### `fn into_cursor(self) -> Option<String>`

Convert the text into an owned cursor, or `None` to use the request’s cursor.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-IntoCursor-for-%26String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#397)

### `impl IntoCursor for &String`

<a id="method.into_cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#398)

#### `fn into_cursor(self) -> Option<String>`

<a id="impl-IntoCursor-for-%26str"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#391)

### `impl IntoCursor for &str`

<a id="method.into_cursor-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#392)

#### `fn into_cursor(self) -> Option<String>`

<a id="impl-IntoCursor-for-String"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#385)

### `impl IntoCursor for String`

<a id="method.into_cursor-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#386)

#### `fn into_cursor(self) -> Option<String>`

<a id="impl-IntoCursor-for-%26Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#409)

### impl\<T\> [IntoCursor](trait.IntoCursor.md) for &[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

<a id="method.into_cursor-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#410)

#### `fn into_cursor(self) -> Option<String>`

<a id="impl-IntoCursor-for-Option%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#403)

### impl\<T\> [IntoCursor](trait.IntoCursor.md) for [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

<a id="method.into_cursor-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#404)

#### `fn into_cursor(self) -> Option<String>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
