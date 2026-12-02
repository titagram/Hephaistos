> Laravel Rust 0.1.4 · `laravel::queue::ChainDispatched` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/enum.ChainDispatched.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#298)

[laravel](../index.md)::[queue](index.md)

# Enum ChainDispatched 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#298)

``` rust
pub enum ChainDispatched {
    Job(JobId),
    Batch(BatchId),
}
```

The first step dispatched by a chain.

<a id="variants"></a>

## Variants

<a id="variant.Job"></a>

### Job([JobId](struct.JobId.md))

The chain started with this job.

<a id="variant.Batch"></a>

### Batch([BatchId](struct.BatchId.md))

The chain started with this batch.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ChainDispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

### `impl Clone for ChainDispatched`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

#### `fn clone(&self) -> ChainDispatched`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-ChainDispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

### `impl Copy for ChainDispatched`

<a id="impl-Debug-for-ChainDispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

### `impl Debug for ChainDispatched`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-ChainDispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

### `impl Eq for ChainDispatched`

<a id="impl-PartialEq-for-ChainDispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

### `impl PartialEq for ChainDispatched`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

#### `fn eq(&self, other: &ChainDispatched) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ChainDispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#297)

### `impl StructuralPartialEq for ChainDispatched`
