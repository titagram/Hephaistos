> Laravel Rust 0.1.4 · `laravel::db::Condition` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Condition.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1204)

[laravel](../index.md)::[db](index.md)

# Struct Condition 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1204)

``` rust
pub struct Condition(/* private fields */);
```

A condition that rows must meet.

Combine conditions with `&` for and, `|` for or, and `!` for not. The operators group as SQL does, so `a & b | c` means `(a and b) or c`. The right side of `&` and `|` may also be a boolean expression or raw SQL, such as `col("active")` or `db::raw!(..)`, and raw SQL may also come first, as in `db::raw!("views > {views}") & col("votes").gt(5)`.

`filter`, `having`, [`any`](fn.any.md "fn laravel::db::any"), and [`all`](fn.all.md "fn laravel::db::all") also take an `Option<Condition>`. A `None` adds no condition, so optional filters need no branching.

``` rust
use laravel::db::{self, col};

let role: Option<&str> = None;
let visible = col("published").eq(true) & !col("deleted_at").is_null();
let promoted = visible.clone() & col("featured") | db::raw!("pinned_until > current_timestamp");
let filter = db::all([Some(visible), role.map(|role| col("role").eq(role))]);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-BitAnd%3CT%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1345)

### impl\<T\> [BitAnd](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitAnd.html)\<T\> for [Condition](struct.Condition.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Condition](struct.Condition.md)\>,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1346)

#### `type Output = Condition`

The resulting type after applying the `&` operator.

<a id="method.bitand"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1348)

#### `fn bitand(self, rhs: T) -> Condition`

Performs the `&` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitAnd.html#tymethod.bitand)

<a id="impl-BitAndAssign%3CT%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1392)

### impl\<T\> [BitAndAssign](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitAndAssign.html)\<T\> for [Condition](struct.Condition.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Condition](struct.Condition.md)\>,

<a id="method.bitand_assign"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1393)

#### `fn bitand_assign(&mut self, rhs: T)`

Performs the `&=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitAndAssign.html#tymethod.bitand_assign)

<a id="impl-BitOr%3CT%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1363)

### impl\<T\> [BitOr](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitOr.html)\<T\> for [Condition](struct.Condition.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Condition](struct.Condition.md)\>,

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1364)

#### `type Output = Condition`

The resulting type after applying the `|` operator.

<a id="method.bitor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1366)

#### `fn bitor(self, rhs: T) -> Condition`

Performs the `|` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitOr.html#tymethod.bitor)

<a id="impl-BitOrAssign%3CT%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1398)

### impl\<T\> [BitOrAssign](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitOrAssign.html)\<T\> for [Condition](struct.Condition.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Condition](struct.Condition.md)\>,

<a id="method.bitor_assign"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1399)

#### `fn bitor_assign(&mut self, rhs: T)`

Performs the `|=` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitOrAssign.html#tymethod.bitor_assign)

<a id="impl-Clone-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1203)

### `impl Clone for Condition`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1203)

#### `fn clone(&self) -> Condition`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-ConditionInternals-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#73)

### `impl ConditionInternals for Condition`

<a id="method.column_test"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#74)

#### `fn column_test(&self) -> Option<ColumnTest<'_>>`

The condition as a test of one column against values, or `None` for any other condition, such as `like`, `has`, `db::raw!`, or a combination with `&`, `|`, or `!`.

<a id="impl-Debug-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1203)

### `impl Debug for Condition`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1203)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CExpr%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1442)

### `impl From<Expr> for Condition`

Use a boolean expression as a condition, such as a boolean column in `filter(col("active"))`.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1443)

#### `fn from(expr: Expr) -> Condition`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1448)

### `impl From<Raw> for Condition`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1449)

#### `fn from(raw: Raw) -> Condition`

Converts to this type from the input type.

<a id="impl-From%3CSearch%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#239)

### `impl From<Search> for Condition`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#240)

#### `fn from(search: Search) -> Condition`

Converts to this type from the input type.

<a id="impl-IntoCondition-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1417)

### `impl IntoCondition for Condition`

<a id="method.into_condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1418)

#### `fn into_condition(self) -> Option<Condition>`

Return the condition, or `None` when there is no condition to add.

<a id="impl-IntoExpr-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1579)

### `impl IntoExpr for Condition`

<a id="method.into_expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1580)

#### `fn into_expr(self) -> Expr`

Convert the value into an expression.

<a id="impl-Not-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1381)

### `impl Not for Condition`

<a id="associatedtype.Output-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1382)

#### `type Output = Condition`

The resulting type after applying the `!` operator.

<a id="method.not"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1384)

#### `fn not(self) -> Condition`

Performs the unary `!` operation using logical or bitwise negation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.Not.html#tymethod.not)
