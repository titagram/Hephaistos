> Laravel Rust 0.1.4 · `laravel::db::ColumnIndex` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.ColumnIndex.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#165)

[laravel](../index.md)::[db](index.md)

# Enum ColumnIndex 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#165)

``` rust
pub enum ColumnIndex<'a> {
    Position(usize),
    Name(Cow<'a, str>),
}
```

A column’s zero-based position or name.

<a id="variants"></a>

## Variants

<a id="variant.Position"></a>

### Position([usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html))

A zero-based position.

<a id="variant.Name"></a>

### Name([Cow](https://doc.rust-lang.org/nightly/alloc/borrow/enum.Cow.html)\<'a, [str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>)

A column name, matched as the backend’s `SQLx` driver matches it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#164)

### impl\<'a\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [ColumnIndex](enum.ColumnIndex.md)\<'a\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#164)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#178)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [ColumnIndex](enum.ColumnIndex.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#179)

#### `fn from(value: &'a str) -> ColumnIndex<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#184)

### `impl From<String> for ColumnIndex<'_>`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#185)

#### `fn from(value: String) -> ColumnIndex<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#172)

### `impl From<usize> for ColumnIndex<'_>`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#173)

#### `fn from(value: usize) -> ColumnIndex<'_>`

Converts to this type from the input type.
