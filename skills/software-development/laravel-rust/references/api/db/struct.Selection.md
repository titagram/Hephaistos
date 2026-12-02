> Laravel Rust 0.1.4 · `laravel::db::Selection` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Selection.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1757)

[laravel](../index.md)::[db](index.md)

# Struct Selection 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1757)

``` rust
pub struct Selection { /* private fields */ }
```

One item of a select list. A string names a column and may give it an alias, such as `"users.name as author"`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1756)

### `impl Clone for Selection`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1756)

#### `fn clone(&self) -> Selection`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1756)

### `impl Debug for Selection`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1756)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26T%3E-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1788)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\> for [Selection](struct.Selection.md)

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Selection](struct.Selection.md)\>,

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1789)

#### `fn from(item: &T) -> Selection`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1773)

### `impl From<&str> for Selection`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1774)

#### `fn from(name: &str) -> Selection`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#594)

### impl\<M, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Column](../model/struct.Column.md)\<M, T\>\> for [Selection](struct.Selection.md)

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#595)

#### `fn from(column: Column<M, T>) -> Selection`

Converts to this type from the input type.

<a id="impl-From%3CExpr%3E-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1794)

### `impl From<Expr> for Selection`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1795)

#### `fn from(expr: Expr) -> Selection`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1800)

### `impl From<Raw> for Selection`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1801)

#### `fn from(raw: Raw) -> Selection`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1782)

### `impl From<String> for Selection`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1783)

#### `fn from(name: String) -> Selection`

Converts to this type from the input type.
