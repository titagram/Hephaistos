> Laravel Rust 0.1.4 · `laravel::db::QueryInfo` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.QueryInfo.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#28)

[laravel](../index.md)::[db](index.md)

# Struct QueryInfo 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#28)

``` rust
#[non_exhaustive]pub struct QueryInfo {
    pub connection: String,
    pub driver: Driver,
    pub sql: String,
    pub bindings: Vec<Binding>,
    pub read: bool,
    pub joined_transaction: bool,
    pub elapsed: ExactDuration,
    pub location: &'static Location<'static>,
}
```

Details about a query that ran, which query listeners receive.

A failed query’s [`QueryError`](struct.QueryError.md "struct laravel::db::QueryError") holds these details too.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The name of the connection the query ran on.

<a id="structfield.driver"></a>

[§](#structfield.driver)`driver: `[<code>Driver</code>](enum.Driver.md)

The connection’s SQL dialect, which tells MariaDB from MySQL.

<a id="structfield.sql"></a>

[§](#structfield.sql)`sql: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The SQL as sent, with placeholders and without bound values.

<a id="structfield.bindings"></a>

[§](#structfield.bindings)`bindings: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>Binding</code>](struct.Binding.md)`>`

The bound values, in placeholder order.

<a id="structfield.read"></a>

[§](#structfield.read)`read: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether a read method, such as `select`, ran the query. A read may still have run on the writer, such as inside a transaction or after a sticky write.

<a id="structfield.joined_transaction"></a>

[§](#structfield.joined_transaction)`joined_transaction: `[<code>bool</code>](https://doc.rust-lang.org/nightly/std/primitive.bool.html)

Whether the query joined a transaction open on its connection without going through `tx`.

<a id="structfield.elapsed"></a>

[§](#structfield.elapsed)`elapsed: `[<code>ExactDuration</code>](../time/struct.ExactDuration.md)

How long the database took to run the query, not counting the wait for a pooled connection.

<a id="structfield.location"></a>

[§](#structfield.location)`location: &'static `[<code>Location</code>](https://doc.rust-lang.org/nightly/core/panic/location/struct.Location.html)`<'static>`

Where the application built the query, such as its `db::query!` call. A transaction’s begin, commit, rollback, or savepoint points inside Laravel.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-QueryInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#26)

### `impl Clone for QueryInfo`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#26)

#### `fn clone(&self) -> QueryInfo`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-QueryInfo"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#26)

### `impl Debug for QueryInfo`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#26)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
