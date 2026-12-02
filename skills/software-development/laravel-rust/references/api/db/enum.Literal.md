> Laravel Rust 0.1.4 · `laravel::db::Literal` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/enum.Literal.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#12)

[laravel](../index.md)::[db](index.md)

# Enum Literal 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#12)

``` rust
pub enum Literal<'a> {
    Null,
    Boolean(bool),
    Integer(i64),
    Unsigned(u64),
    Float(f64),
    Text(Cow<'a, str>),
    Binary(Cow<'a, [u8]>),
}
```

A value to write into SQL as a literal with [`Connection::escape`](struct.Connection.md#method.escape "method laravel::db::Connection::escape").

Bind values instead wherever SQL accepts a parameter. Every primitive and `Option` of one converts into a `Literal`, with `None` as SQL NULL.

<a id="variants"></a>

## Variants

<a id="variant.Null"></a>

### Null

SQL NULL.

<a id="variant.Boolean"></a>

### Boolean([bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html))

A boolean.

<a id="variant.Integer"></a>

### Integer([i64](https://doc.rust-lang.org/nightly/std/primitive.i64.html))

A signed integer.

<a id="variant.Unsigned"></a>

### Unsigned([u64](https://doc.rust-lang.org/nightly/std/primitive.u64.html))

An unsigned integer.

<a id="variant.Float"></a>

### Float([f64](https://doc.rust-lang.org/nightly/std/primitive.f64.html))

A finite floating-point number.

<a id="variant.Text"></a>

### Text([Cow](https://doc.rust-lang.org/nightly/alloc/borrow/enum.Cow.html)\<'a, [str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>)

Unicode text, without NUL characters.

<a id="variant.Binary"></a>

### Binary([Cow](https://doc.rust-lang.org/nightly/alloc/borrow/enum.Cow.html)\<'a, \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html)\]\>)

Arbitrary bytes.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#11)

### impl\<'a\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Literal](enum.Literal.md)\<'a\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#11)

#### `fn clone(&self) -> Literal<'a>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#11)

### impl\<'a\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Literal](enum.Literal.md)\<'a\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#11)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#41)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a \[[u8](https://doc.rust-lang.org/nightly/std/primitive.u8.html)\]\> for [Literal](enum.Literal.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#42)

#### `fn from(value: &'a [u8]) -> Literal<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#29)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\> for [Literal](enum.Literal.md)\<'a\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#30)

#### `fn from(value: &'a str) -> Literal<'a>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#53)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [Literal](enum.Literal.md)\<'\_\>

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Literal](enum.Literal.md)\<'\_\>\>,

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#54)

#### `fn from(value: Option<T>) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#35)

### `impl From<String> for Literal<'_>`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#36)

#### `fn from(value: String) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#47)

### `impl From<Vec<u8>> for Literal<'_>`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#48)

#### `fn from(value: Vec<u8>) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#70)

### `impl From<bool> for Literal<'_>`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#70)

#### `fn from(value: bool) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#69)

### `impl From<f32> for Literal<'_>`

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#69)

#### `fn from(value: f32) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#69)

### `impl From<f64> for Literal<'_>`

<a id="method.from-7"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#69)

#### `fn from(value: f64) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#67)

### `impl From<i8> for Literal<'_>`

<a id="method.from-8"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#67)

#### `fn from(value: i8) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#67)

### `impl From<i16> for Literal<'_>`

<a id="method.from-9"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#67)

#### `fn from(value: i16) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#67)

### `impl From<i32> for Literal<'_>`

<a id="method.from-10"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#67)

#### `fn from(value: i32) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#67)

### `impl From<i64> for Literal<'_>`

<a id="method.from-11"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#67)

#### `fn from(value: i64) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#68)

### `impl From<u8> for Literal<'_>`

<a id="method.from-12"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#68)

#### `fn from(value: u8) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#68)

### `impl From<u16> for Literal<'_>`

<a id="method.from-13"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#68)

#### `fn from(value: u16) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#68)

### `impl From<u32> for Literal<'_>`

<a id="method.from-14"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#68)

#### `fn from(value: u32) -> Literal<'_>`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#68)

### `impl From<u64> for Literal<'_>`

<a id="method.from-15"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/literal.rs#68)

#### `fn from(value: u64) -> Literal<'_>`

Converts to this type from the input type.
