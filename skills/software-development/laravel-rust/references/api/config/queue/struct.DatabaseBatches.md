> Laravel Rust 0.1.4 · `laravel::config::queue::DatabaseBatches` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.DatabaseBatches.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#851)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct DatabaseBatches 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#851)

``` rust
pub struct DatabaseBatches {
    pub connection: Option<String>,
    pub table: String,
    pub jobs_table: String,
}
```

The two database tables where batches are kept, with one row for each batch and one row for each of its jobs.

``` rust
use laravel::config::queue::DatabaseBatches;

let batches = DatabaseBatches::new()
    .connection("reporting")
    .table("report_batches")
    .jobs_table("report_batch_jobs");
```

<a id="fields"></a>

## Fields

<a id="structfield.connection"></a>

[§](#structfield.connection)`connection: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The name of the database connection, or `None` for the default connection.

<a id="structfield.table"></a>

[§](#structfield.table)`table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table of batches, optionally qualified by its schema.

<a id="structfield.jobs_table"></a>

[§](#structfield.jobs_table)`jobs_table: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The table of the batches’ jobs, optionally qualified by its schema.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-DatabaseBatches"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#860)

### `impl DatabaseBatches`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#864)

#### `pub fn new() -> DatabaseBatches`

Returns batches kept in the `job_batches` and `job_batch_jobs` tables of the default database connection.

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#874)

#### `pub fn connection(self, name: impl Into<String>) -> DatabaseBatches`

Sets the named database connection to use instead of the default connection.

<a id="method.table"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#881)

#### `pub fn table(self, table: impl Into<String>) -> DatabaseBatches`

Sets the table for the batches.

<a id="method.jobs_table"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#888)

#### `pub fn jobs_table(self, table: impl Into<String>) -> DatabaseBatches`

Sets the table for the batches’ jobs.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-DatabaseBatches"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#850)

### `impl Clone for DatabaseBatches`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#850)

#### `fn clone(&self) -> DatabaseBatches`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-DatabaseBatches"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#850)

### `impl Debug for DatabaseBatches`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#850)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-DatabaseBatches"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#894)

### `impl Default for DatabaseBatches`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#895)

#### `fn default() -> DatabaseBatches`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-DatabaseBatches"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#850)

### `impl Eq for DatabaseBatches`

<a id="impl-PartialEq-for-DatabaseBatches"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#850)

### `impl PartialEq for DatabaseBatches`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#850)

#### `fn eq(&self, other: &DatabaseBatches) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-DatabaseBatches"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#850)

### `impl StructuralPartialEq for DatabaseBatches`
