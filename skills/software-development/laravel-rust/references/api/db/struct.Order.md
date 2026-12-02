> Laravel Rust 0.1.4 · `laravel::db::Order` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Order.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1929)

[laravel](../index.md)::[db](index.md)

# Struct Order 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1929)

``` rust
pub struct Order { /* private fields */ }
```

One item of an `order by`, which is either a column name in ascending order or an expression with a direction.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1928)

### `impl Clone for Order`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1928)

#### `fn clone(&self) -> Order`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1928)

### `impl Debug for Order`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1928)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1936)

### `impl From<&str> for Order`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1937)

#### `fn from(name: &str) -> Order`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#588)

### impl\<M, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Column](../model/struct.Column.md)\<M, T\>\> for [Order](struct.Order.md)

where T: [Decode](trait.Decode.md),

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#589)

#### `fn from(column: Column<M, T>) -> Order`

Converts to this type from the input type.

<a id="impl-From%3CExpr%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1948)

### `impl From<Expr> for Order`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1949)

#### `fn from(expr: Expr) -> Order`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1954)

### `impl From<Raw> for Order`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1955)

#### `fn from(raw: Raw) -> Order`

Converts to this type from the input type.

<a id="impl-From%3CRelationCount%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#110)

### `impl From<RelationCount> for Order`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#111)

#### `fn from(count: RelationCount) -> Order`

Converts to this type from the input type.

<a id="impl-From%3CSearch%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#246)

### `impl From<Search> for Order`

Order by the search’s [relevance](struct.Search.md#method.relevance "method laravel::db::Search::relevance"), with the most relevant rows first.

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#247)

#### `fn from(search: Search) -> Order`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1942)

### `impl From<String> for Order`

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1943)

#### `fn from(name: String) -> Order`

Converts to this type from the input type.

<a id="impl-OrderInternals-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#117)

### `impl OrderInternals for Order`

<a id="method.column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#118)

#### `fn column(&self) -> (Option<(&[String], &str)>, Direction)`

The qualifiers and name of the column the order sorts by, or `None` for an order by another expression, with its direction.
