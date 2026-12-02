> Laravel Rust 0.1.4 · `laravel::queue::JobList` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.JobList.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#472)

[laravel](../index.md)::[queue](index.md)

# Struct JobList 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#472)

``` rust
pub struct JobList(/* private fields */);
```

The jobs waiting in a chain or a batch, as a test sees them.

The list holds each job’s name and the job as you dispatched it. A batch that’s a step of a chain is named `batch`, and [`batch`](#method.batch "method laravel::queue::JobList::batch") returns it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-JobList"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#474)

### `impl JobList`

<a id="method.len"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#482)

#### `pub fn len(&self) -> usize`

The number of jobs in the list.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#488)

#### `pub fn is_empty(&self) -> bool`

Whether the list has no jobs.

<a id="method.names"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#494)

#### `pub fn names(&self) -> Vec<&str>`

Each job’s name in order, as `Job::NAME` gives it, with `batch` for a batch.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#506)

#### `pub fn get<J>(&self, index: usize) -> Option<Arc<J>>`

where J: [Job](trait.Job.md),

The job at `index`, decoded as a worker would read it.

Returns `None` when there’s no job at `index` or when the job there is of another type.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the job at `index` is of this type but its payload doesn’t decode.

<a id="method.batch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#519)

#### `pub fn batch(&self, index: usize) -> Option<PushedBatch>`

The batch at `index`, or `None` when there’s no batch there.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-JobList"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#471)

### `impl Clone for JobList`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#471)

#### `fn clone(&self) -> JobList`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-JobList"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#471)

### `impl Debug for JobList`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#471)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-JobList"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#471)

### `impl Default for JobList`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#471)

#### `fn default() -> JobList`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
