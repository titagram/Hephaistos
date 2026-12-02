> Laravel Rust 0.1.4 · `laravel::db::Raw` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Raw.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1480)

[laravel](../index.md)::[db](index.md)

# Struct Raw 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1480)

``` rust
pub struct Raw { /* private fields */ }
```

Raw SQL with its bound values, which [`db::raw!`](macro.raw.md "macro laravel::db::raw") returns.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1492)

### `impl Raw`

<a id="method.alias"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1494)

#### `pub fn alias(self, alias: impl Into<String>) -> Selection`

Select this SQL under a name.

<a id="method.asc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1499)

#### `pub fn asc(self) -> Order`

Order by this SQL in ascending order.

<a id="method.desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1511)

#### `pub fn desc(self) -> Order`

Order by this SQL in descending order. Set the direction with this method instead of writing it in the SQL, because the builder adds a direction after the SQL.

``` rust
use laravel::db;

let query = db::table("orders").order_by(db::raw!("total - discount").desc());
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-BitAnd%3CT%3E-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1454)

### impl\<T\> [BitAnd](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitAnd.html)\<T\> for [Raw](struct.Raw.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Condition](struct.Condition.md)\>,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1455)

#### `type Output = Condition`

The resulting type after applying the `&` operator.

<a id="method.bitand"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1457)

#### `fn bitand(self, rhs: T) -> Condition`

Performs the `&` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitAnd.html#tymethod.bitand)

<a id="impl-BitOr%3CT%3E-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1462)

### impl\<T\> [BitOr](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitOr.html)\<T\> for [Raw](struct.Raw.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Condition](struct.Condition.md)\>,

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1463)

#### `type Output = Condition`

The resulting type after applying the `|` operator.

<a id="method.bitor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1465)

#### `fn bitor(self, rhs: T) -> Condition`

Performs the `|` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitOr.html#tymethod.bitor)

<a id="impl-Clone-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1479)

### `impl Clone for Raw`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1479)

#### `fn clone(&self) -> Raw`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1479)

### `impl Debug for Raw`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1479)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CRaw%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1179)

### `impl From<Raw> for Expr`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1180)

#### `fn from(raw: Raw) -> Expr`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1448)

### `impl From<Raw> for Condition`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1449)

#### `fn from(raw: Raw) -> Condition`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1800)

### `impl From<Raw> for Selection`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1801)

#### `fn from(raw: Raw) -> Selection`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1954)

### `impl From<Raw> for Order`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1955)

#### `fn from(raw: Raw) -> Order`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Source"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2023)

### `impl From<Raw> for Source`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#2024)

#### `fn from(raw: Raw) -> Source`

Converts to this type from the input type.

<a id="impl-InOrderOfColumn%3CV%3E-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1680)

### impl\<V\> [InOrderOfColumn](trait.InOrderOfColumn.md)\<V\> for [Raw](struct.Raw.md)

<a id="impl-IntoColumn-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1636)

### `impl IntoColumn for Raw`

<a id="method.into_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1637)

#### `fn into_column(self) -> Expr`

Convert the value into a column expression.

<a id="impl-IntoCondition-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1429)

### `impl IntoCondition for Raw`

<a id="method.into_condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1430)

#### `fn into_condition(self) -> Option<Condition>`

Return the condition, or `None` when there is no condition to add.

<a id="impl-IntoExpr-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1573)

### `impl IntoExpr for Raw`

<a id="method.into_expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1574)

#### `fn into_expr(self) -> Expr`

Convert the value into an expression.

<a id="impl-Not-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1470)

### `impl Not for Raw`

<a id="associatedtype.Output-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1471)

#### `type Output = Condition`

The resulting type after applying the `!` operator.

<a id="method.not"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1473)

#### `fn not(self) -> Condition`

Performs the unary `!` operation using logical or bitwise negation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.Not.html#tymethod.not)

<a id="impl-OrderColumn%3C()%3E-for-Raw"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1727)

### `impl OrderColumn<()> for Raw`
