> Laravel Rust 0.1.4 · `laravel::db::ResultSet` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.ResultSet.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#331)

[laravel](../index.md)::[db](index.md)

# Struct ResultSet 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#331)

``` rust
#[non_exhaustive]pub struct ResultSet<DB>where
    DB: Backend,{
    pub rows: Vec<<DB as Database>::Row>,
    pub result: <DB as Database>::QueryResult,
}
```

One result set from [`Query::select_result_sets`](struct.Query.md#method.select_result_sets "method laravel::db::Query::select_result_sets"), including sets with no rows.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.rows"></a>

[§](#structfield.rows)`rows: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<<DB as `[<code>Database</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)`>::`[<code>Row</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Row)`>`

The set’s rows.

<a id="structfield.result"></a>

[§](#structfield.result)`result: <DB as `[<code>Database</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)`>::`[<code>QueryResult</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.QueryResult)

The set’s native result, with its affected-row count and, on MySQL and SQLite, the last inserted ID.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ResultSet%3CDB%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#339)

### impl\<DB\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [ResultSet](struct.ResultSet.md)\<DB\>

where DB: [Backend](trait.Backend.md), \<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[Row](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.Row): [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html), \<DB as [Database](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html)\>::[QueryResult](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/trait.Database.html#associatedtype.QueryResult): [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/query.rs#344)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
