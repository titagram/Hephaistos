> Laravel Rust 0.1.4 · `laravel::queue::PushedBatch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.PushedBatch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#571)

[laravel](../index.md)::[queue](index.md)

# Struct PushedBatch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#571)

``` rust
pub struct PushedBatch(/* private fields */);
```

A batch that a [`QueueFake`](struct.QueueFake.md "struct laravel::queue::QueueFake") recorded, or a batch that’s a step of a chain, with its jobs, name, and options.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PushedBatch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#573)

### `impl PushedBatch`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#576)

#### `pub const fn id(&self) -> BatchId`

The batch’s ID, which awaiting the batch’s dispatch returned.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#582)

#### `pub fn name(&self) -> Option<&str>`

The batch’s name, if it has one.

<a id="method.jobs"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#589)

#### `pub fn jobs(&self) -> JobList`

The batch’s jobs, in the order they were given. For a chain in the batch, the list holds the chain’s first job.

<a id="method.chain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#603)

#### `pub fn chain(&self, index: usize) -> JobList`

The jobs chained after the batch’s job at `index`, in the order they’ll run.

The list is empty for a job that isn’t a chain.

<a id="method.then"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#615)

#### `pub fn then(&self) -> CallbackList`

The callbacks the batch calls once every one of its jobs has succeeded.

<a id="method.catch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#621)

#### `pub fn catch(&self) -> CallbackList`

The callbacks the batch calls when the first of its jobs fails for good.

<a id="method.finally"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#627)

#### `pub fn finally(&self) -> CallbackList`

The callbacks the batch calls once every one of its jobs has run.

<a id="method.allows_failures"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#633)

#### `pub const fn allows_failures(&self) -> bool`

Whether the batch keeps running when a job fails for good.

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#639)

#### `pub fn connection(&self) -> Option<&str>`

The connection the batch sends its jobs to, or `None` if it didn’t choose one.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#645)

#### `pub fn queue(&self) -> Option<&str>`

The queue the batch sends its jobs to, or `None` if it didn’t choose one.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-PushedBatch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#570)

### `impl Clone for PushedBatch`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#570)

#### `fn clone(&self) -> PushedBatch`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-PushedBatch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#570)

### `impl Debug for PushedBatch`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#570)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
