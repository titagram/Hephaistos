> Laravel Rust 0.1.4 · `laravel::queue::events::JobOutcome` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/events/enum.JobOutcome.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#72)

[laravel](../../index.md)::[queue](../index.md)::[events](index.md)

# Enum JobOutcome 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#72)

``` rust
#[non_exhaustive]pub enum JobOutcome {
    Succeeded,
    Released,
    Deleted,
    Debounced,
    MissingModels,
    Retrying,
    Failed,
}
```

How an attempt of a job ended.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Succeeded"></a>

### Succeeded

The attempt finished, and the job was removed from its queue.

<a id="variant.Released"></a>

### Released

The attempt released the job to run again after a delay.

<a id="variant.Deleted"></a>

### Deleted

The attempt deleted the job.

<a id="variant.Debounced"></a>

### Debounced

A later dispatch of the debounced job replaced this one, so the job was removed without running.

<a id="variant.MissingModels"></a>

### MissingModels

The row of one of the job’s models was gone, so the job was removed without running, and its chain ended.

<a id="variant.Retrying"></a>

### Retrying

The attempt failed, and the job will be retried after its backoff.

<a id="variant.Failed"></a>

### Failed

The attempt failed, and the job failed for good.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JobOutcome"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

### `impl Clone for JobOutcome`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

#### `fn clone(&self) -> JobOutcome`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-JobOutcome"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

### `impl Copy for JobOutcome`

<a id="impl-Debug-for-JobOutcome"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

### `impl Debug for JobOutcome`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-JobOutcome"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#91)

### `impl Display for JobOutcome`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#92)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-JobOutcome"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

### `impl Eq for JobOutcome`

<a id="impl-PartialEq-for-JobOutcome"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

### `impl PartialEq for JobOutcome`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

#### `fn eq(&self, other: &JobOutcome) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-JobOutcome"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/events.rs#70)

### `impl StructuralPartialEq for JobOutcome`
