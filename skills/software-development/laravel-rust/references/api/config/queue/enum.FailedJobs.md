> Laravel Rust 0.1.4 · `laravel::config::queue::FailedJobs` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/enum.FailedJobs.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#760)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Enum FailedJobs 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#760)

``` rust
#[non_exhaustive]pub enum FailedJobs {
    Database(DatabaseFailedJobs),
    Discard,
}
```

Where jobs that have failed for good are kept.

Failed jobs from every driver except `cloud` go here, so the `redis` and `sqs` drivers need a database feature unless failed jobs are discarded. When the table is missing, the worker reports that it couldn’t keep the job, and the job is lost.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Database"></a>

### Database([DatabaseFailedJobs](struct.DatabaseFailedJobs.md))

Keeps failed jobs in a database table. The application creates the table with the failed jobs table schema.

<a id="variant.Discard"></a>

### Discard

Keeps no failed jobs. A job that fails for good is reported, then discarded.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#758)

### `impl Clone for FailedJobs`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#758)

#### `fn clone(&self) -> FailedJobs`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#758)

### `impl Debug for FailedJobs`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#758)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-FailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#768)

### `impl Default for FailedJobs`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#769)

#### `fn default() -> FailedJobs`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-FailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#758)

### `impl Eq for FailedJobs`

<a id="impl-From%3CDatabaseFailedJobs%3E-for-FailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#774)

### `impl From<DatabaseFailedJobs> for FailedJobs`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#775)

#### `fn from(failed: DatabaseFailedJobs) -> FailedJobs`

Converts to this type from the input type.

<a id="impl-PartialEq-for-FailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#758)

### `impl PartialEq for FailedJobs`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#758)

#### `fn eq(&self, other: &FailedJobs) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-FailedJobs"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#758)

### `impl StructuralPartialEq for FailedJobs`
