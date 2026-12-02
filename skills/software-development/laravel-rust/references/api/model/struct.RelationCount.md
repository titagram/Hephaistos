> Laravel Rust 0.1.4 · `laravel::model::RelationCount` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.RelationCount.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#51)

[laravel](../index.md)::[model](index.md)

# Struct RelationCount 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#51)

``` rust
pub struct RelationCount(/* private fields */);
```

The number of a model’s related rows, such as `User::posts.count()`, which a query computes for each row it reads.

Compare the count with a number to filter a query by it, or call `asc` or `desc` to order by it:

``` rust
let prolific = User::query().filter(User::posts.count().ge(3)).get().await?;

let popular = User::query()
    .filter(User::posts.count_where(Post::votes.gt(10)).ge(3) | User::admin.eq(true))
    .order_by(User::posts.count().desc())
    .get()
    .await?;
```

A comparison only accepts a whole number:

[ⓘ](struct.RelationCount.md)

``` rust
let condition = User::posts.count().ge("3");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RelationCount"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#53)

### `impl RelationCount`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#59)

#### `pub fn eq(self, count: impl ComparableTo<u64>) -> Condition`

Matches rows whose count equals `count`.

<a id="method.ne"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#64)

#### `pub fn ne(self, count: impl ComparableTo<u64>) -> Condition`

Matches rows whose count doesn’t equal `count`.

<a id="method.lt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#69)

#### `pub fn lt(self, count: impl ComparableTo<u64>) -> Condition`

Matches rows whose count is less than `count`.

<a id="method.le"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#74)

#### `pub fn le(self, count: impl ComparableTo<u64>) -> Condition`

Matches rows whose count is less than or equal to `count`.

<a id="method.gt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#79)

#### `pub fn gt(self, count: impl ComparableTo<u64>) -> Condition`

Matches rows whose count is greater than `count`.

<a id="method.ge"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#84)

#### `pub fn ge(self, count: impl ComparableTo<u64>) -> Condition`

Matches rows whose count is greater than or equal to `count`.

<a id="method.between"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#89)

#### `pub fn between( self, low: impl ComparableTo<u64>, high: impl ComparableTo<u64>, ) -> Condition`

Matches rows whose count is between `low` and `high`, including both ends.

<a id="method.asc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#94)

#### `pub fn asc(self) -> Order`

Orders by the count, smallest first.

<a id="method.desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#99)

#### `pub fn desc(self) -> Order`

Orders by the count, largest first.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-RelationCount"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#49)

### `impl Clone for RelationCount`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#49)

#### `fn clone(&self) -> RelationCount`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-RelationCount"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#49)

### `impl Debug for RelationCount`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#49)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CRelationCount%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#110)

### `impl From<RelationCount> for Order`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#111)

#### `fn from(count: RelationCount) -> Order`

Converts to this type from the input type.

<a id="impl-IntoExpr-for-RelationCount"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#104)

### `impl IntoExpr for RelationCount`

<a id="method.into_expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/aggregate.rs#105)

#### `fn into_expr(self) -> Expr`

Convert the value into an expression.
