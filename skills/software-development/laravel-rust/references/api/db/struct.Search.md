> Laravel Rust 0.1.4 · `laravel::db::Search` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.Search.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#158)

[laravel](../index.md)::[db](index.md)

# Struct Search 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#158)

``` rust
pub struct Search { /* private fields */ }
```

A full-text search that [`search`](fn.search.md "fn laravel::db::search") returns. Its methods choose how the database reads the terms.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#176)

### `impl Search`

<a id="method.language"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#182)

#### `pub fn language(self, language: impl Into<String>) -> Search`

Set the PostgreSQL text search configuration, which splits the columns and the terms into words. The default is `english`.

The name may contain only letters, digits, and `_`. MySQL ignores the configuration and uses the full-text index’s parser instead.

<a id="method.phrase"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#189)

#### `pub fn phrase(self) -> Search`

On PostgreSQL, match the terms as a phrase, with the words next to each other and in order. The query fails on MySQL.

<a id="method.websearch"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#195)

#### `pub fn websearch(self) -> Search`

On PostgreSQL, read the terms as a web search engine does. Quotes mark a phrase, `or` joins alternatives, and `-` before a word excludes it. The query fails on MySQL.

<a id="method.boolean"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#202)

#### `pub fn boolean(self) -> Search`

On MySQL, read the terms in boolean mode. A `+` before a word requires it, a `-` before a word excludes it, and a `*` after a word matches it as a prefix. The query fails on PostgreSQL.

<a id="method.expanded"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#208)

#### `pub fn expanded(self) -> Search`

On MySQL, run the search a second time with words added from the best matches, which finds related rows. The query fails on PostgreSQL.

<a id="method.relevance"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#229)

#### `pub fn relevance(&self) -> Expr`

Return how well each row matches, as a number that you may select or order by. A higher number means a more relevant row.

PostgreSQL computes the score with `ts_rank`, and MySQL with `match .. against`. Ordering by the search itself, as in `order_by(search)`, orders by this score with the most relevant rows first.

``` rust
use laravel::db;

let search = db::search(["title", "body"], "query builder");
let articles = db::table("articles")
    .select(("title", search.relevance().alias("score")))
    .filter(search.clone())
    .order_by(search);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-BitAnd%3CT%3E-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#252)

### impl\<T\> [BitAnd](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitAnd.html)\<T\> for [Search](struct.Search.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Condition](struct.Condition.md)\>,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#253)

#### `type Output = Condition`

The resulting type after applying the `&` operator.

<a id="method.bitand"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#255)

#### `fn bitand(self, rhs: T) -> Condition`

Performs the `&` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitAnd.html#tymethod.bitand)

<a id="impl-BitOr%3CT%3E-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#260)

### impl\<T\> [BitOr](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitOr.html)\<T\> for [Search](struct.Search.md)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Condition](struct.Condition.md)\>,

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#261)

#### `type Output = Condition`

The resulting type after applying the `|` operator.

<a id="method.bitor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#263)

#### `fn bitor(self, rhs: T) -> Condition`

Performs the `|` operation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.BitOr.html#tymethod.bitor)

<a id="impl-Clone-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#156)

### `impl Clone for Search`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#156)

#### `fn clone(&self) -> Search`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#156)

### `impl Debug for Search`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#156)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CSearch%3E-for-Condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#239)

### `impl From<Search> for Condition`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#240)

#### `fn from(search: Search) -> Condition`

Converts to this type from the input type.

<a id="impl-From%3CSearch%3E-for-Order"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#246)

### `impl From<Search> for Order`

Order by the search’s [relevance](#method.relevance "method laravel::db::Search::relevance"), with the most relevant rows first.

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#247)

#### `fn from(search: Search) -> Order`

Converts to this type from the input type.

<a id="impl-IntoCondition-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#276)

### `impl IntoCondition for Search`

<a id="method.into_condition"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#277)

#### `fn into_condition(self) -> Option<Condition>`

Return the condition, or `None` when there is no condition to add.

<a id="impl-Not-for-Search"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#268)

### `impl Not for Search`

<a id="associatedtype.Output-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#269)

#### `type Output = Condition`

The resulting type after applying the `!` operator.

<a id="method.not"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/builder/expr.rs#271)

#### `fn not(self) -> Condition`

Performs the unary `!` operation using logical or bitwise negation. [Read more](https://doc.rust-lang.org/nightly/core/ops/bit/trait.Not.html#tymethod.not)
