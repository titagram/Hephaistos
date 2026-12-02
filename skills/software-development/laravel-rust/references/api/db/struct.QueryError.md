> Laravel Rust 0.1.4 · `laravel::db::QueryError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/struct.QueryError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#96)

[laravel](../index.md)::[db](index.md)

# Struct QueryError 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#96)

``` rust
#[non_exhaustive]pub struct QueryError {
    pub query: QueryInfo,
    /* private fields */
}
```

The context of a failed query: the database’s reason and the query that failed.

The error’s message starts with the reason, followed by the connection, the driver, and the SQL with its placeholders:

``` text
no such table: posts (Connection: primary, Driver: SQLite, SQL: SELECT * FROM posts)
```

[`Error::is`](../struct.Error.md#method.is "method laravel::Error::is") still reports a failed query’s error as a [`sqlx::Error`](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/enum.Error.html "enum laravel::db::sqlx::Error"). To read the failed query, call [`Error::downcast_ref`](../struct.Error.md#method.downcast_ref "method laravel::Error::downcast_ref") with `QueryError`:

``` rust
use laravel::db::{self, QueryError};

let error = db::query!("SELECT * FROM posts").select().await.unwrap_err();

if let Some(failed) = error.downcast_ref::<QueryError>() {
    tracing::warn!(connection = %failed.query.connection, sql = %failed.query.sql, "{error}");
}
```

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.query"></a>

[§](#structfield.query)`query: `[<code>QueryInfo</code>](struct.QueryInfo.md)

The query that failed.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-QueryError"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#94)

### `impl Clone for QueryError`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#94)

#### `fn clone(&self) -> QueryError`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-QueryError"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#94)

### `impl Debug for QueryError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#94)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-QueryError"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#102)

### `impl Display for QueryError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#103)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Error-for-QueryError"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/diagnostics.rs#119)

### `impl Error for QueryError`

<a id="method.source"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#111)

#### `fn source(&self) -> Option<&(dyn Error + 'static)>`

Returns the lower-level source of this error, if any. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source)

<a id="method.description"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#137)

#### `fn description(&self) -> &str`

👎Deprecated since 1.42.0:

use the Display impl or to_string()

[Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.description)

<a id="method.cause"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#147)

#### `fn cause(&self) -> Option<&dyn Error>`

👎Deprecated since 1.33.0:

replaced by Error::source, which can support downcasting

Replaced by [`Error::source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source").

<a id="method.provide"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#260)

#### `fn provide<'a>(&'a self, request: &mut Request<'a>)`

🔬This is a nightly-only experimental API. (`error_generic_member_access`)

Provides type-based access to context intended for error reports. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.provide)
