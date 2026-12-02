> Laravel Rust 0.1.4 · `laravel::queue::Batch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.Batch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#534)

[laravel](../index.md)::[queue](index.md)

# Struct Batch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#534)

``` rust
pub struct Batch { /* private fields */ }
```

A snapshot of a batch at the time it was read, with its job counts and the times it was created, cancelled, and finished.

`Batch` serializes to JSON, so a route can return it to show a batch’s progress.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#547)

### `impl Batch`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#593)

#### `pub const fn id(&self) -> BatchId`

The batch’s ID.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#599)

#### `pub fn name(&self) -> Option<&str>`

The name the batch was dispatched with, if any.

<a id="method.total_jobs"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#606)

#### `pub const fn total_jobs(&self) -> u64`

The number of jobs in the batch, including the later jobs of its chains and the jobs added to it.

<a id="method.pending_jobs"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#614)

#### `pub const fn pending_jobs(&self) -> u64`

The number of the batch’s jobs that haven’t succeeded or been skipped.

A failed job counts as pending until a retry of it succeeds.

<a id="method.failed_jobs"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#621)

#### `pub const fn failed_jobs(&self) -> u64`

The number of the batch’s jobs that have failed for good and haven’t succeeded on a retry since.

<a id="method.processed_jobs"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#627)

#### `pub const fn processed_jobs(&self) -> u64`

The number of the batch’s jobs that have succeeded or been skipped.

<a id="method.progress"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#633)

#### `pub const fn progress(&self) -> u8`

The percentage of the batch’s jobs that have been processed, from 0 to 100.

<a id="method.created_at"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#639)

#### `pub const fn created_at(&self) -> Timestamp`

When the batch was dispatched.

<a id="method.cancelled_at"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#645)

#### `pub const fn cancelled_at(&self) -> Option<Timestamp>`

When the batch was cancelled, if it was.

<a id="method.finished_at"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#651)

#### `pub const fn finished_at(&self) -> Option<Timestamp>`

When every job of the batch had run, or `None` if some jobs haven’t run yet.

<a id="method.is_finished"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#658)

#### `pub const fn is_finished(&self) -> bool`

Whether every job of the batch has run, meaning each job has succeeded, failed, or been skipped.

<a id="method.is_cancelled"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#664)

#### `pub const fn is_cancelled(&self) -> bool`

Whether the batch has been cancelled.

<a id="method.has_failures"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#670)

#### `pub const fn has_failures(&self) -> bool`

Whether any of the batch’s jobs has failed for good.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

### `impl Clone for Batch`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

#### `fn clone(&self) -> Batch`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

### `impl Debug for Batch`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

### `impl Eq for Batch`

<a id="impl-PartialEq-for-Batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

### `impl PartialEq for Batch`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

#### `fn eq(&self, other: &Batch) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

### `impl Serialize for Batch`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#533)

### `impl StructuralPartialEq for Batch`
