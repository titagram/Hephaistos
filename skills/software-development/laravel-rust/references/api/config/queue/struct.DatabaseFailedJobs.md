> Laravel Rust 0.1.4 · `laravel::config::queue::DatabaseFailedJobs` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.DatabaseFailedJobs.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#790)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct DatabaseFailedJobs 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#790)

``` rust
pub struct DatabaseFailedJobs {
    pub connection: Option<String>,
    pub table: String,
}
```

The database table where failed jobs are kept.

``` rust
use laravel::config::queue::DatabaseFailedJobs;

let failed = DatabaseFailedJobs::new()
    .connection("reporting")
    .table("failed_report_jobs");
```

<a id="fields"></a>

## Fields

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The name of the database connection, or `None` for the default connection.

<a id="structfield.table"></a>

[§](#structfield.table)`table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table, optionally qualified by its schema, such as `queue.failed_jobs`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-DatabaseFailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#797)

### `impl DatabaseFailedJobs`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#800)

#### `pub fn new() -> DatabaseFailedJobs`

Returns failed jobs kept in the `failed_jobs` table of the default database connection.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#809)

#### `pub fn from_env(env: &Env) -> DatabaseFailedJobs`

Returns failed jobs that read `DB_QUEUE_FAILED_CONNECTION` and `DB_QUEUE_FAILED_TABLE`. A variable that isn’t set keeps the default from [`DatabaseFailedJobs::new`](#method.new "associated function laravel::config::queue::DatabaseFailedJobs::new").

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#820)

#### `pub fn connection(self, name: impl Into<String>) -> DatabaseFailedJobs`

Sets the named database connection to use instead of the default connection.

<a id="method.table"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#827)

#### `pub fn table(self, table: impl Into<String>) -> DatabaseFailedJobs`

Sets the table, optionally qualified by its schema.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DatabaseFailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#789)

### `impl Clone for DatabaseFailedJobs`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#789)

#### `fn clone(&self) -> DatabaseFailedJobs`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-DatabaseFailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#789)

### `impl Debug for DatabaseFailedJobs`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#789)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-DatabaseFailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#833)

### `impl Default for DatabaseFailedJobs`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#834)

#### `fn default() -> DatabaseFailedJobs`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-DatabaseFailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#789)

### `impl Eq for DatabaseFailedJobs`

<a id="impl-From%3CDatabaseFailedJobs%3E-for-FailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#774)

### `impl From<DatabaseFailedJobs> for FailedJobs`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#775)

#### `fn from(failed: DatabaseFailedJobs) -> FailedJobs`

Converts to this type from the input type.

<a id="impl-PartialEq-for-DatabaseFailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#789)

### `impl PartialEq for DatabaseFailedJobs`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#789)

#### `fn eq(&self, other: &DatabaseFailedJobs) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-DatabaseFailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#789)

### `impl StructuralPartialEq for DatabaseFailedJobs`
