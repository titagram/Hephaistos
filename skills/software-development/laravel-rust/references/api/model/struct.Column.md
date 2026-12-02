> Laravel Rust 0.1.4 · `laravel::model::Column` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Column.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#101)

[laravel](../index.md)::[model](index.md)

# Struct Column 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#101)

``` rust
pub struct Column<M, T> { /* private fields */ }
```

A column of model `M` whose values have type `T`, such as `User::email`.

`#[model]` adds a column for each field. A column works wherever a query takes a column, such as `order_by`, `add_select`, and `pluck`, and the query qualifies it with the model’s table. Its comparisons only accept values of the column’s type:

``` rust
use laravel::model::model;
use laravel::time::Timestamp;

#[model]
pub struct Post {
    pub id: i64,
    pub title: String,
    pub votes: i64,
    pub published_at: Option<Timestamp>,
    pub created_at: Timestamp,
    pub updated_at: Timestamp,
}

let posts = Post::query()
    .filter(Post::title.starts_with("Laravel") & Post::votes.ge(10))
    .filter(!Post::published_at.is_null() & Post::updated_at.gt(Post::created_at))
    .order_by(Post::votes.desc())
    .get()
    .await?;
```

Comparing with a value of another type doesn’t compile:

[ⓘ](struct.Column.md)

``` rust
let condition = User::id.eq("x");
```

A comparison or `is_in` also accepts a single-column subquery, such as a model query narrowed with [`Builder::select_column`](../db/struct.Builder.md#method.select_column "method laravel::db::Builder::select_column") or a `db::table` query:

``` rust
let active = User::query().filter(User::active.eq(true)).select_column(User::id);
let average = Post::query().select_column(Post::votes.avg());

let posts = Post::query()
    .filter(Post::user_id.is_in(active) & Post::votes.gt(average))
    .get()
    .await?;
```

A model query selects every column, so it isn’t a subquery:

[ⓘ](struct.Column.md)

``` rust
let condition = User::id.is_in(User::query());
```

A list of another type doesn’t compile either:

[ⓘ](struct.Column.md)

``` rust
let condition = User::id.is_in(["x"]);
```

Only a column of an `Option` type has `is_null`:

[ⓘ](struct.Column.md)

``` rust
let condition = User::name.is_null();
```

Only a text column has `like`, `starts_with`, `ends_with`, and `contains`:

[ⓘ](struct.Column.md)

``` rust
let condition = User::votes.contains("1");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#123)

### impl\<M, T\> [Column](struct.Column.md)\<M, T\>

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#142)

#### `pub const fn name(&self) -> &'static str`

Returns the column’s name, without the table.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#158)

### impl\<M, T\> [Column](struct.Column.md)\<M, T\>

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#162)

#### `pub fn eq(self, value: impl ComparableTo<T>) -> Condition`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Matches rows where the column equals `value`.

On a column of an `Option` type, `eq(None)` matches rows where the column is NULL.

<a id="method.ne"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#177)

#### `pub fn ne(self, value: impl ComparableTo<T>) -> Condition`

Matches rows where the column doesn’t equal `value`.

On a column of an `Option` type, `ne(None)` matches rows where the column isn’t NULL.

<a id="method.is_distinct_from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#185)

#### `pub fn is_distinct_from(self, value: impl ComparableTo<T>) -> Condition`

Matches rows where the column differs from `value`, treating NULL as a value of its own.

Unlike [`Self::ne`](#method.ne "method laravel::model::Column::ne"), a NULL column matches when `value` isn’t NULL. Negate the condition with `!` for a null-safe equality check where NULL matches NULL.

<a id="method.lt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#190)

#### `pub fn lt(self, value: impl ComparableTo<T>) -> Condition`

Matches rows where the column is less than `value`.

<a id="method.le"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#195)

#### `pub fn le(self, value: impl ComparableTo<T>) -> Condition`

Matches rows where the column is less than or equal to `value`.

<a id="method.gt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#200)

#### `pub fn gt(self, value: impl ComparableTo<T>) -> Condition`

Matches rows where the column is greater than `value`.

<a id="method.ge"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#205)

#### `pub fn ge(self, value: impl ComparableTo<T>) -> Condition`

Matches rows where the column is greater than or equal to `value`.

<a id="method.is_in"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#211)

#### `pub fn is_in(self, values: impl ComparableList<T>) -> Condition`

Matches rows where the column equals one of `values`, or one of the rows of a `db::table` subquery. An empty list matches no rows.

<a id="method.is_not_in"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#217)

#### `pub fn is_not_in(self, values: impl ComparableList<T>) -> Condition`

Matches rows where the column doesn’t equal any of `values`, or any of the rows of a `db::table` subquery. An empty list matches every row.

<a id="method.between"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#222)

#### `pub fn between( self, low: impl ComparableTo<T>, high: impl ComparableTo<T>, ) -> Condition`

Matches rows where the column is between `low` and `high`, including both ends.

<a id="method.asc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#227)

#### `pub fn asc(self) -> Order`

where T: [Decode](../db/trait.Decode.md),

Orders by this column, smallest first.

<a id="method.desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#235)

#### `pub fn desc(self) -> Order`

where T: [Decode](../db/trait.Decode.md),

Orders by this column, largest first.

<a id="method.expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#253)

#### `pub fn expr(self) -> Expr`

Returns the column as an expression qualified with its table, such as `"users"."email"`.

<a id="method.count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#258)

#### `pub fn count(self) -> Expr`

Counts rows with a non-null value in this column (`COUNT(column)`).

<a id="method.count_distinct"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#263)

#### `pub fn count_distinct(self) -> Expr`

Counts distinct non-null values in this column (`COUNT(DISTINCT column)`).

<a id="method.sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#268)

#### `pub fn sum(self) -> Expr`

Sums the values of this column (`SUM(column)`).

<a id="method.avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#273)

#### `pub fn avg(self) -> Expr`

Averages the values of this column (`AVG(column)`).

<a id="method.min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#278)

#### `pub fn min(self) -> Expr`

Returns the smallest value of this column (`MIN(column)`).

<a id="method.max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#283)

#### `pub fn max(self) -> Expr`

Returns the largest value of this column (`MAX(column)`).

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#288)

### impl\<M, T\> [Column](struct.Column.md)\<M, [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\>

<a id="method.is_null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#291)

#### `pub fn is_null(self) -> Condition`

Matches rows where the column is NULL. Use [`is_not_null`](#method.is_not_null "method laravel::model::Column::is_not_null") or negate the condition with `!` to match rows where the column isn’t NULL.

<a id="method.is_not_null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#296)

#### `pub fn is_not_null(self) -> Condition`

Matches rows where the column isn’t NULL.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#341)

### impl\<M, T\> [Column](struct.Column.md)\<M, T\>

where [ZonedDateTime](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html): [ComparableTo](trait.ComparableTo.md)\<T\>,

Conditions that compare a `Timestamp` or `Option<Timestamp>` column with [`laravel::now()`](../fn.now.md "fn laravel::now").

Each method reads the application’s clock when you call it, so a test that travels in time changes the result. A NULL value meets neither a condition nor its negation.

``` rust
use laravel::model::model;
use laravel::time::Timestamp;

#[model]
pub struct Invoice {
    pub id: i64,
    pub paid_at: Option<Timestamp>,
    pub due_at: Timestamp,
}

let overdue = Invoice::query()
    .filter(Invoice::due_at.is_past() & Invoice::paid_at.is_null())
    .get()
    .await?;

let due_today = Invoice::query().filter(Invoice::due_at.is_today()).get().await?;

let due_later = Invoice::query()
    .filter(!Invoice::due_at.is_before_today())
    .get()
    .await?;
```

A column of another type doesn’t have these methods:

[ⓘ](struct.Column.md)

``` rust
let condition = User::name.is_past();
```

<a id="method.is_past"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#350)

#### `pub fn is_past(self) -> Condition`

Matches rows where the column is earlier than now. Negate the condition with `!` to match now or later.

The condition is the same as [`Expr::is_past`](../db/struct.Expr.md#method.is_past "method laravel::db::Expr::is_past").

<a id="method.is_future"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#359)

#### `pub fn is_future(self) -> Condition`

Matches rows where the column is later than now. Negate the condition with `!` to match now or earlier.

The condition is the same as [`Expr::is_future`](../db/struct.Expr.md#method.is_future "method laravel::db::Expr::is_future").

<a id="method.is_today"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#367)

#### `pub fn is_today(self) -> Condition`

Matches rows where the column falls on today’s date in UTC.

The condition is the same as [`Expr::is_today`](../db/struct.Expr.md#method.is_today "method laravel::db::Expr::is_today").

<a id="method.is_before_today"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#374)

#### `pub fn is_before_today(self) -> Condition`

Matches rows where the column falls on a date before today in UTC. Negate the condition with `!` to match today or later.

<a id="method.is_after_today"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#381)

#### `pub fn is_after_today(self) -> Condition`

Matches rows where the column falls on a date after today in UTC. Negate the condition with `!` to match today or earlier.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#397)

### impl\<M, T\> [Column](struct.Column.md)\<M, T\>

where T: \_\_Text,

<a id="method.like"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#403)

#### `pub fn like(self, pattern: impl AsRef<str>) -> Condition`

Matches rows where the column matches `pattern`, in which `%` matches any text and `_` matches one character.

PostgreSQL ignores case. MySQL and SQLite also ignore case with their default collations, but SQLite only ignores the case of ASCII letters.

<a id="method.like_case_sensitive"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#411)

#### `pub fn like_case_sensitive(self, pattern: impl AsRef<str>) -> Condition`

Matches rows where the column matches `pattern`, treating upper and lower case as different on every database.

The condition is the same as [`Expr::like_case_sensitive`](../db/struct.Expr.md#method.like_case_sensitive "method laravel::db::Expr::like_case_sensitive").

<a id="method.starts_with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#419)

#### `pub fn starts_with(self, text: impl AsRef<str>) -> Condition`

Matches rows where the column starts with `text`.

The `%` and `_` characters in `text` match only themselves. Each database ignores case the same way it does for [`Self::like`](#method.like "method laravel::model::Column::like").

<a id="method.ends_with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#426)

#### `pub fn ends_with(self, text: impl AsRef<str>) -> Condition`

Matches rows where the column ends with `text`.

As with [`Self::starts_with`](#method.starts_with "method laravel::model::Column::starts_with"), the `%` and `_` characters in `text` match only themselves.

<a id="method.contains"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#433)

#### `pub fn contains(self, text: impl AsRef<str>) -> Condition`

Matches rows where the column contains `text`.

As with [`Self::starts_with`](#method.starts_with "method laravel::model::Column::starts_with"), the `%` and `_` characters in `text` match only themselves.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#448)

### impl\<M, T\> [Column](struct.Column.md)\<M, T\>

where T: \_\_Date,

<a id="method.date"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#451)

#### `pub fn date(self) -> Expr`

Returns the date part of this column, as [`Expr::date`](../db/struct.Expr.md#method.date "method laravel::db::Expr::date").

<a id="method.year"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#457)

#### `pub fn year(self) -> Expr`

Returns the year of this column as an integer, as [`Expr::year`](../db/struct.Expr.md#method.year "method laravel::db::Expr::year").

<a id="method.month"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#463)

#### `pub fn month(self) -> Expr`

Returns the month of this column as an integer from 1 to 12, as [`Expr::month`](../db/struct.Expr.md#method.month "method laravel::db::Expr::month").

<a id="method.day"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#469)

#### `pub fn day(self) -> Expr`

Returns the day of the month of this column as an integer from 1 to 31, as [`Expr::day`](../db/struct.Expr.md#method.day "method laravel::db::Expr::day").

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#484)

### impl\<M, T\> [Column](struct.Column.md)\<M, T\>

where T: \_\_Time,

<a id="method.time"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#487)

#### `pub fn time(self) -> Expr`

Returns the time part of this column, as [`Expr::time`](../db/struct.Expr.md#method.time "method laravel::db::Expr::time").

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#503)

### impl\<M, T\> [Column](struct.Column.md)\<M, T\>

where T: \_\_Json,

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#511)

#### `pub fn path(self, path: impl AsRef<str>) -> Expr`

Returns an expression for the JSON value at `path` inside this column, qualified with the model’s table.

Separate nested object keys with `->` and index arrays with `[n]`, such as `User::preferences.path("theme")`, `User::preferences.path("notifications->email")`, or `User::preferences.path("languages[0]")`.

<a id="method.json_contains"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#517)

#### `pub fn json_contains<'a>(self, value: impl Into<Value<'a>>) -> Condition`

Matches rows where this JSON column contains `value`, as [`Expr::json_contains`](../db/struct.Expr.md#method.json_contains "method laravel::db::Expr::json_contains").

<a id="method.json_length"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#523)

#### `pub fn json_length(self) -> Expr`

Returns the number of elements in this JSON array column, as [`Expr::json_length`](../db/struct.Expr.md#method.json_length "method laravel::db::Expr::json_length").

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#535)

### impl\<M, T\> [Column](struct.Column.md)\<M, T\>

where T: \_\_Vector,

<a id="method.cosine_distance"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#539)

#### `pub fn cosine_distance(self, embedding: &[f32]) -> Expr`

Returns the cosine distance between this vector column and `embedding`, as [`Expr::cosine_distance`](../db/struct.Expr.md#method.cosine_distance "method laravel::db::Expr::cosine_distance").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#109)

### impl\<M, T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Column](struct.Column.md)\<M, T\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#110)

#### `fn clone(&self) -> Column<M, T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#716)

### impl\<N, T\> [ComparableTo](trait.ComparableTo.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\> for [Column](struct.Column.md)\<N, T\>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#710)

### impl\<N, T\> [ComparableTo](trait.ComparableTo.md)\<T\> for [Column](struct.Column.md)\<N, T\>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#718)

### impl\<N, T\> [ComparableTo](trait.ComparableTo.md)\<T\> for [Column](struct.Column.md)\<N, [Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#115)

### impl\<M, T\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Column](struct.Column.md)\<M, T\>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#117)

### impl\<M, T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Column](struct.Column.md)\<M, T\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#118)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#582)

### impl\<M, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Column](struct.Column.md)\<M, T\>\> for [Expr](../db/struct.Expr.md)

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#583)

#### `fn from(column: Column<M, T>) -> Expr`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#588)

### impl\<M, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Column](struct.Column.md)\<M, T\>\> for [Order](../db/struct.Order.md)

where T: [Decode](../db/trait.Decode.md),

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#589)

#### `fn from(column: Column<M, T>) -> Order`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#594)

### impl\<M, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Column](struct.Column.md)\<M, T\>\> for [Selection](../db/struct.Selection.md)

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#595)

#### `fn from(column: Column<M, T>) -> Selection`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#556)

### impl\<M, T, V\> [InOrderOfColumn](../db/trait.InOrderOfColumn.md)\<V\> for [Column](struct.Column.md)\<M, T\>

where V: [ComparableTo](trait.ComparableTo.md)\<T\>,

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#550)

### impl\<M, T\> [IntoColumn](../db/trait.IntoColumn.md) for [Column](struct.Column.md)\<M, T\>

<a id="method.into_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#551)

#### `fn into_column(self) -> Expr`

Convert the value into a column expression.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#544)

### impl\<M, T\> [IntoExpr](../db/trait.IntoExpr.md) for [Column](struct.Column.md)\<M, T\>

<a id="method.into_expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#545)

#### `fn into_expr(self) -> Expr`

Convert the value into an expression.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#576)

### impl\<M, C, T\> [OrderColumn](../db/trait.OrderColumn.md)\<M\> for [Column](struct.Column.md)\<C, T\>

where M: [Model](trait.Model.md), C: QueryTable\<M\>, T: [Decode](../db/trait.Decode.md),
