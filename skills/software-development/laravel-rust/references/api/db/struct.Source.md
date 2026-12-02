> Laravel Rust 0.1.4 · `laravel::db::Source` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Source.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1964)

[laravel](../index.md)::[db](index.md)

# Struct Source 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1964)

``` rust
pub struct Source(/* private fields */);
```

A table that a query reads from or joins. It may be a table name with an optional alias, such as `"users as u"`, a subquery from [`sub`](fn.sub.md "fn laravel::db::sub"), or raw SQL. A query from [`union`](fn.union.md "fn laravel::db::union") reads from the rows of its queries.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1963)

### `impl Clone for Source`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1963)

#### `fn clone(&self) -> Source`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1963)

### `impl Debug for Source`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1963)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2007)

### `impl From<&str> for Source`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2008)

#### `fn from(text: &str) -> Source`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2023)

### `impl From<Raw> for Source`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2024)

#### `fn from(raw: Raw) -> Source`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2017)

### `impl From<String> for Source`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2018)

#### `fn from(text: String) -> Source`

Converts to this type from the input type.
