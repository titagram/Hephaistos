> Laravel Rust 0.1.4 · `laravel::db::Expr` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Expr.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#572)

[laravel](../index.md)::[db](index.md)

# Struct Expr 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#572)

``` rust
pub struct Expr(/* private fields */);
```

A SQL expression, which may be a column, a bound value, arithmetic, a function, an aggregate, a subquery, or raw SQL.

Build an expression with [`col`](fn.col.md "fn laravel::db::col"), [`expr`](fn.expr.md "fn laravel::db::expr"), [`db::raw!`](macro.raw.md "macro laravel::db::raw"), or arithmetic on another expression, such as `col("votes") + 1`. Compare it with methods such as [`Expr::eq`](#method.eq "method laravel::db::Expr::eq") to get a [`Condition`](struct.Condition.md "struct laravel::db::Condition").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#657)

### `impl Expr`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#690)

#### `pub fn eq(self, other: impl IntoExpr) -> Condition`

Compare with `=`, which holds when this expression equals `other`. Comparing with a NULL value, such as `None::<i64>`, matches the rows where this expression is NULL.

<a id="method.ne"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#696)

#### `pub fn ne(self, other: impl IntoExpr) -> Condition`

Compare with `<>`, which holds when this expression doesn’t equal `other`. Comparing with a NULL value, such as `None::<i64>`, matches the rows where this expression isn’t NULL.

<a id="method.lt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#701)

#### `pub fn lt(self, other: impl IntoExpr) -> Condition`

Compare with `<`, which holds when this expression is less than `other`.

<a id="method.le"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#706)

#### `pub fn le(self, other: impl IntoExpr) -> Condition`

Compare with `<=`, which holds when this expression is less than or equal to `other`.

<a id="method.gt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#711)

#### `pub fn gt(self, other: impl IntoExpr) -> Condition`

Compare with `>`, which holds when this expression is greater than `other`.

<a id="method.ge"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#716)

#### `pub fn ge(self, other: impl IntoExpr) -> Condition`

Compare with `>=`, which holds when this expression is greater than or equal to `other`.

<a id="method.is_in"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#741)

#### `pub fn is_in(self, list: impl IntoList) -> Condition`

Check with `in (...)` that this expression is in a list of values, such as `[1, 2]` or `&ids`, or in the rows of a query. An empty list matches no rows.

``` rust
use laravel::db::{self, col};

let ids = vec![3, 7, 42];
let listed = col("id").is_in(&ids);
let authors = col("id").is_in(db::table("posts").select(["user_id"]));
```

<a id="method.is_not_in"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#753)

#### `pub fn is_not_in(self, list: impl IntoList) -> Condition`

Check with `not in (...)` that this expression is not in a list of values, such as `[1, 2]` or `&ids`, or in the rows of a query. An empty list matches every row.

``` rust
use laravel::db::col;

let other = col("id").is_not_in([1, 2, 3]);
```

<a id="method.is_null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#759)

#### `pub fn is_null(self) -> Condition`

Check with `is null` that this expression is NULL. Use [`is_not_null`](#method.is_not_null "method laravel::db::Expr::is_not_null") or negate the condition with `!` for `is not null`.

<a id="method.is_not_null"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#764)

#### `pub fn is_not_null(self) -> Condition`

Check with `is not null` that this expression isn’t NULL.

<a id="method.is_distinct_from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#784)

#### `pub fn is_distinct_from(self, other: impl IntoExpr) -> Condition`

Return a condition that holds when this expression and `other` differ, treating NULL as a value of its own.

NULL is distinct from every other value, and not distinct from NULL. Negate the condition with `!` for an equality that matches NULL to NULL. It compiles to `is distinct from` on PostgreSQL, `is not` on SQLite, and `<=>` on MySQL.

``` rust
use laravel::db::{self, col};

let manager_id: Option<i64> = None;
let changed = db::table("teams").filter(col("manager_id").is_distinct_from(manager_id));

let same_parent = db::table("folders")
    .filter(!col("parent_id").is_distinct_from(col("origin_parent_id")));
```

<a id="method.between"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#790)

#### `pub fn between(self, low: impl IntoExpr, high: impl IntoExpr) -> Condition`

Check with `between low and high` that this expression lies between the two bounds, inclusive. The bounds are expressions, so they may be columns.

<a id="method.like"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#799)

#### `pub fn like(self, pattern: impl IntoExpr) -> Condition`

Match a `like` pattern, such as `col("name").like("%taylor%")`.

PostgreSQL compares the column as text with `ilike`, so the match ignores case. MySQL and SQLite use `like`, which ignores case with MySQL’s default collations and for ASCII letters on SQLite.

<a id="method.like_case_sensitive"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#823)

#### `pub fn like_case_sensitive(self, pattern: impl IntoExpr) -> Condition`

Match a `like` pattern that tells upper and lower case apart, on every database and with any collation.

PostgreSQL compares the column as text with `like`. MySQL and MariaDB compare it with the `utf8mb4_bin` collation, and SQLite turns the pattern into a `glob` pattern.

``` rust
use laravel::db::{self, col};

let codes = db::table("coupons").filter(col("code").like_case_sensitive("SUMMER%"));
let lowercase = db::table("coupons").filter(!col("code").like_case_sensitive("%SUMMER%"));
```

On SQLite, the pattern must be a text value, not a column or SQL. If it isn’t, the query fails when it runs.

<a id="method.starts_with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#842)

#### `pub fn starts_with(self, text: impl AsRef<str>) -> Condition`

Match rows where this expression starts with `text`.

The `%`, `_`, and `\` characters in `text` match only themselves. Each database ignores case the same way it does for [`Self::like`](#method.like "method laravel::db::Expr::like").

``` rust
use laravel::db::{self, col};

let admins = db::table("users").filter(col("name").starts_with("Admin"));
```

<a id="method.ends_with"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#856)

#### `pub fn ends_with(self, text: impl AsRef<str>) -> Condition`

Match rows where this expression ends with `text`.

As with [`Self::starts_with`](#method.starts_with "method laravel::db::Expr::starts_with"), the `%`, `_`, and `\` characters in `text` match only themselves.

``` rust
use laravel::db::{self, col};

let team = db::table("users").filter(col("email").ends_with("@laravel.com"));
```

<a id="method.contains"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#870)

#### `pub fn contains(self, text: impl AsRef<str>) -> Condition`

Match rows where this expression contains `text`.

As with [`Self::starts_with`](#method.starts_with "method laravel::db::Expr::starts_with"), the `%`, `_`, and `\` characters in `text` match only themselves.

``` rust
use laravel::db::{self, col};

let matches = db::table("posts").filter(col("title").contains("100%"));
```

<a id="method.json_contains"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#916)

#### `pub fn json_contains<'a>(self, value: impl Into<Value<'a>>) -> Condition`

Return a condition that holds when the JSON value at this column’s path contains `value`.

A scalar `value` matches an equal value, or an array that has an element equal to it. An array `value` matches when the JSON value contains every one of its elements. Negate the condition with `!`. When the path is missing or NULL, the condition doesn’t match, so its negation does. On PostgreSQL, MySQL, and MariaDB, `value` may also be a JSON object, matching any JSON object that contains all of its key-value pairs.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error on SQLite when the query runs if `value` is a JSON object or an array containing objects or arrays.

``` rust
use laravel::db::{self, col};

let english = db::table("users").filter(col("options->languages").json_contains("en"));

let both = db::table("users")
    .filter(col("options->languages").json_contains(["en", "de"]));

let not_admin = db::table("users").filter(!col("roles").json_contains("admin"));
```

<a id="method.json_has_key"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#932)

#### `pub fn json_has_key(self) -> Condition`

Return a condition that holds when the last key of this column’s JSON path exists, even when the key holds JSON null. An index such as `options->languages[1]` checks that the array has that element.

``` rust
use laravel::db::{self, col};

let configured = db::table("users").filter(col("options->theme").json_has_key());
let unconfigured = db::table("users").filter(!col("options->theme").json_has_key());
```

If the column has no JSON path, the query fails when it runs.

<a id="method.json_length"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#945)

#### `pub fn json_length(self) -> Expr`

Return the number of elements in the JSON array at this column’s path.

``` rust
use laravel::db::{self, col};

let multilingual = db::table("users")
    .filter(col("options->languages").json_length().gt(1));
```

<a id="method.cosine_distance"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#970)

#### `pub fn cosine_distance(self, embedding: &[f32]) -> Expr`

Return the cosine distance between this vector column and `embedding`.

The distance is 0 when the vectors point in the same direction, 1 when they’re perpendicular, and up to 2 when they point in opposite directions. It works on PostgreSQL with the pgvector extension and on MariaDB 11.7 or later. A NULL vector has no distance, and ordering by the distance puts those rows last in both directions.

You may filter, order, and select with the distance as with any other expression:

``` rust
use laravel::db::{self, col};

let embedding: Vec<f32> = vec![0.12, -0.53, 0.88];
let distance = col("embedding").cosine_distance(&embedding);
let documents = db::table("documents")
    .select(("title", distance.clone().alias("distance")))
    .filter(distance.clone().le(0.3))
    .order_by(distance)
    .limit(10);
```

<a id="method.date"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#976)

#### `pub fn date(self) -> Expr`

Return the date part of a date and time.

<a id="method.time"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#982)

#### `pub fn time(self) -> Expr`

Return the time part of a date and time.

<a id="method.year"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#988)

#### `pub fn year(self) -> Expr`

Return the year of a date, as an integer.

<a id="method.month"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#994)

#### `pub fn month(self) -> Expr`

Return the month of a date, as an integer from 1 to 12.

<a id="method.day"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1000)

#### `pub fn day(self) -> Expr`

Return the day of the month of a date, as an integer from 1 to 31.

<a id="method.is_past"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1029)

#### `pub fn is_past(self) -> Condition`

Return a condition that holds when this date and time is earlier than [`laravel::now()`](../fn.now.md "fn laravel::now").

`is_past` reads the clock when you call it, so a test must travel before it builds the condition. Negate the condition with `!` to match now or later. A NULL value is neither in the past nor in the future, so the negated condition leaves it out too.

``` rust
use laravel::db::{self, col};

let overdue = db::table("invoices").filter(col("due_at").is_past());
let started = db::table("events").filter(!col("starts_at").is_future());
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics outside the application, as [`laravel::now()`](../fn.now.md "fn laravel::now") does.

<a id="method.is_future"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1041)

#### `pub fn is_future(self) -> Condition`

Return a condition that holds when this date and time is later than [`laravel::now()`](../fn.now.md "fn laravel::now"). Negate the condition with `!` to match now or earlier. As with [`Self::is_past`](#method.is_past "method laravel::db::Expr::is_past"), a NULL value matches neither condition.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics outside the application, as [`laravel::now()`](../fn.now.md "fn laravel::now") does.

<a id="method.is_today"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1062)

#### `pub fn is_today(self) -> Condition`

Return a condition that holds when this date and time falls on [today](../time/fn.today.md "fn laravel::time::today") in UTC, which is the timezone of the application’s clock. Like [`Self::is_past`](#method.is_past "method laravel::db::Expr::is_past"), it reads the clock when you call it.

``` rust
use laravel::db::{self, col};

let todays_orders = db::table("orders").filter(col("created_at").is_today());
let upcoming = db::table("events").filter(!col("starts_at").is_before_today());
```

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics outside the application, as [`laravel::now()`](../fn.now.md "fn laravel::now") does.

<a id="method.is_before_today"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1073)

#### `pub fn is_before_today(self) -> Condition`

Return a condition that holds when this date and time falls on a day before [today](../time/fn.today.md "fn laravel::time::today") in UTC. Negate the condition with `!` to match today or later.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics outside the application, as [`laravel::now()`](../fn.now.md "fn laravel::now") does.

<a id="method.is_after_today"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1085)

#### `pub fn is_after_today(self) -> Condition`

Return a condition that holds when this date and time falls on a day after [today](../time/fn.today.md "fn laravel::time::today") in UTC. Negate the condition with `!` to match today or earlier.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics outside the application, as [`laravel::now()`](../fn.now.md "fn laravel::now") does.

<a id="method.count"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1092)

#### `pub fn count(self) -> Expr`

Count the non-NULL values of this expression with `count(...)`. `col("*").count()` counts rows.

<a id="method.count_distinct"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1104)

#### `pub fn count_distinct(self) -> Expr`

Count the different non-NULL values of this expression with `count(distinct ...)`.

``` rust
use laravel::db::{self, col};

let buyers = db::table("orders").select([col("user_id").count_distinct().alias("buyers")]);
```

<a id="method.sum"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1110)

#### `pub fn sum(self) -> Expr`

Add up the values of this expression with `sum(...)`.

<a id="method.avg"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1116)

#### `pub fn avg(self) -> Expr`

Average the values of this expression with `avg(...)`.

<a id="method.min"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1122)

#### `pub fn min(self) -> Expr`

Return the smallest value of this expression with `min(...)`.

<a id="method.max"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1128)

#### `pub fn max(self) -> Expr`

Return the largest value of this expression with `max(...)`.

<a id="method.alias"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1138)

#### `pub fn alias(self, alias: impl Into<String>) -> Selection`

Select this expression under another name, such as `col("created_at").max().alias("last_posted_at")`.

<a id="method.asc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1146)

#### `pub fn asc(self) -> Order`

Order by this expression in ascending order.

<a id="method.desc"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1151)

#### `pub fn desc(self) -> Order`

Order by this expression in descending order.

<a id="method.order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1156)

#### `pub fn order(self, direction: Direction) -> Order`

Order by this expression in the given direction, such as one parsed from a request.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Add%3CR%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

### impl\<R\> [Add](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html)\<R\> for [Expr](struct.Expr.md)

where R: [IntoExpr](trait.IntoExpr.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `type Output = Expr`

The resulting type after applying the `+` operator.

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `fn add(self, rhs: R) -> Expr`

Performs the `+` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Add.html#tymethod.add)

<a id="impl-Clone-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#571)

### `impl Clone for Expr`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#571)

#### `fn clone(&self) -> Expr`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#571)

### `impl Debug for Expr`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#571)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Div%3CR%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

### impl\<R\> [Div](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Div.html)\<R\> for [Expr](struct.Expr.md)

where R: [IntoExpr](trait.IntoExpr.md),

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `type Output = Expr`

The resulting type after applying the `/` operator.

<a id="method.div"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `fn div(self, rhs: R) -> Expr`

Performs the `/` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Div.html#tymethod.div)

<a id="impl-ExprInternals-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#111)

### `impl ExprInternals for Expr`

<a id="method.like_text"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/internals.rs#112)

#### `fn like_text(self, prefix: &str, text: &str, suffix: &str) -> Condition`

A `like` match of `prefix`, `text`, and `suffix`, where `%` and `_` in `text` match only themselves, as a text column’s `contains` and `starts_with` build.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#582)

### impl\<M, T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Column](../model/struct.Column.md)\<M, T\>\> for [Expr](struct.Expr.md)

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/column.rs#583)

#### `fn from(column: Column<M, T>) -> Expr`

Converts to this type from the input type.

<a id="impl-From%3CExpr%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1442)

### `impl From<Expr> for Condition`

Use a boolean expression as a condition, such as a boolean column in `filter(col("active"))`.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1443)

#### `fn from(expr: Expr) -> Condition`

Converts to this type from the input type.

<a id="impl-From%3CExpr%3E-for-Selection"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1794)

### `impl From<Expr> for Selection`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1795)

#### `fn from(expr: Expr) -> Selection`

Converts to this type from the input type.

<a id="impl-From%3CExpr%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1948)

### `impl From<Expr> for Order`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1949)

#### `fn from(expr: Expr) -> Order`

Converts to this type from the input type.

<a id="impl-From%3CRaw%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1179)

### `impl From<Raw> for Expr`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1180)

#### `fn from(raw: Raw) -> Expr`

Converts to this type from the input type.

<a id="impl-From%3CTarget%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#424)

### `impl From<Target> for Expr`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#425)

#### `fn from(target: Target) -> Expr`

Converts to this type from the input type.

<a id="impl-From%3CVector%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#111)

### `impl From<Vector> for Expr`

<a id="method.from-6"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#112)

#### `fn from(vector: Vector) -> Expr`

Converts to this type from the input type.

<a id="impl-InOrderOfColumn%3CV%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1680)

### impl\<V\> [InOrderOfColumn](trait.InOrderOfColumn.md)\<V\> for [Expr](struct.Expr.md)

<a id="impl-IntoColumn-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1630)

### `impl IntoColumn for Expr`

<a id="method.into_column"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1631)

#### `fn into_column(self) -> Expr`

Convert the value into a column expression.

<a id="impl-IntoCondition-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1423)

### `impl IntoCondition for Expr`

<a id="method.into_condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1424)

#### `fn into_condition(self) -> Option<Condition>`

Return the condition, or `None` when there is no condition to add.

<a id="impl-IntoExpr-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1567)

### `impl IntoExpr for Expr`

<a id="method.into_expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1568)

#### `fn into_expr(self) -> Expr`

Convert the value into an expression.

<a id="impl-Mul%3CR%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

### impl\<R\> [Mul](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Mul.html)\<R\> for [Expr](struct.Expr.md)

where R: [IntoExpr](trait.IntoExpr.md),

<a id="associatedtype.Output-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `type Output = Expr`

The resulting type after applying the `*` operator.

<a id="method.mul"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `fn mul(self, rhs: R) -> Expr`

Performs the `*` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Mul.html#tymethod.mul)

<a id="impl-OrderColumn%3C()%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1727)

### `impl OrderColumn<()> for Expr`

<a id="impl-Rem%3CR%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

### impl\<R\> [Rem](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Rem.html)\<R\> for [Expr](struct.Expr.md)

where R: [IntoExpr](trait.IntoExpr.md),

<a id="associatedtype.Output-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `type Output = Expr`

The resulting type after applying the `%` operator.

<a id="method.rem"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `fn rem(self, rhs: R) -> Expr`

Performs the `%` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Rem.html#tymethod.rem)

<a id="impl-Sub%3CR%3E-for-Expr"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

### impl\<R\> [Sub](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html)\<R\> for [Expr](struct.Expr.md)

where R: [IntoExpr](trait.IntoExpr.md),

<a id="associatedtype.Output-4"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `type Output = Expr`

The resulting type after applying the `-` operator.

<a id="method.sub"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#1177)

#### `fn sub(self, rhs: R) -> Expr`

Performs the `-` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/arith/trait.Sub.html#tymethod.sub)
