> Laravel Rust 0.1.4 · `laravel::queue::QueueFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.QueueFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#84)

[laravel](../index.md)::[queue](index.md)

# Struct QueueFake 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#84)

``` rust
pub struct QueueFake { /* private fields */ }
```

An active queue fake and its typed assertions.

The handle isn’t cloneable, because its lifetime decides when the fake is active.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-QueueFake"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#88)

### `impl QueueFake`

<a id="method.only"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#95)

#### `pub fn only<J>(self) -> QueueFake`

where J: [Job](trait.Job.md),

Fake only the selected job types.

Jobs of other types are pushed normally, and the fake doesn’t record them. The first call switches the fake from all jobs to a selection, and each later call adds a type. Configure the selection before you dispatch jobs.

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#109)

#### `pub fn except<J>(self) -> QueueFake`

where J: [Job](trait.Job.md),

Fake every job type except this one.

Jobs of the excluded types are pushed normally, and the fake doesn’t record them. Each later call excludes another type. Configure the selection before you dispatch jobs.

<a id="method.pushed"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#120)

#### `pub fn pushed<J>(&self) -> Vec<Pushed<J>>`

where J: [Job](trait.Job.md),

Return the recorded jobs of this type in dispatch order, each decoded as a worker would read it.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when a recorded job’s payload doesn’t decode.

<a id="method.assert_pushed"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#152)

#### `pub fn assert_pushed<J>(&self) -> &QueueFake`

where J: [Job](trait.Job.md),

Assert that at least one job of this type was dispatched.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when no job of this type was recorded. The message names the expected job and the recorded jobs.

<a id="method.assert_pushed_where"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#171)

#### `pub fn assert_pushed_where<J>( &self, predicate: impl Fn(&Pushed<J>) -> bool, ) -> &QueueFake`

where J: [Job](trait.Job.md),

Assert that at least one job of this type satisfies the predicate.

The predicate receives a [`Pushed`](struct.Pushed.md "struct laravel::queue::Pushed"), which dereferences to the job and also reports the job’s queue, connection, and delay.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when no matching job was recorded, or if the predicate panics.

<a id="method.assert_pushed_times"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#188)

#### `pub fn assert_pushed_times<J>(&self, expected: usize) -> &QueueFake`

where J: [Job](trait.Job.md),

Assert that jobs of this type were dispatched exactly `expected` times, which may be zero.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the count differs.

<a id="method.assert_not_pushed"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#205)

#### `pub fn assert_not_pushed<J>(&self) -> &QueueFake`

where J: [Job](trait.Job.md),

Assert that no job of this type was dispatched.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when one or more jobs of this type were recorded.

<a id="method.assert_not_pushed_where"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#217)

#### `pub fn assert_not_pushed_where<J>( &self, predicate: impl Fn(&Pushed<J>) -> bool, ) -> &QueueFake`

where J: [Job](trait.Job.md),

Assert that no job of this type satisfies the predicate.

Other jobs of the same type may still have been dispatched.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when a matching job was recorded, or if the predicate panics.

<a id="method.assert_chained"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#240)

#### `pub fn assert_chained<C>(&self) -> &QueueFake`

where C: [JobTypes](trait.JobTypes.md),

Assert that a chain of these job types was dispatched.

The assertion looks for a job of the first type whose chain holds the other types in order, as in `assert_chained::<(ShipOrder, RecordShipment)>()`. To check the jobs’ data, read [`Pushed::chain`](struct.Pushed.md#method.chain "method laravel::queue::Pushed::chain") in [`assert_pushed_where`](#method.assert_pushed_where "method laravel::queue::QueueFake::assert_pushed_where").

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when no job of the first type was recorded with that chain. The message names the recorded chains.

<a id="method.assert_pushed_without_chain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#258)

#### `pub fn assert_pushed_without_chain<J>(&self) -> &QueueFake`

where J: [Job](trait.Job.md),

Assert that a job of this type was dispatched without a chain.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when every recorded job of this type has a chain, or when no job of this type was recorded.

<a id="method.batches"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#291)

#### `pub fn batches(&self) -> Vec<PushedBatch>`

Return the batches dispatched while this fake was active, in dispatch order.

The fake records every batch, whatever [`only`](#method.only "method laravel::queue::QueueFake::only") and [`except`](#method.except "method laravel::queue::QueueFake::except") select, and pushes none of the batches’ jobs.

<a id="method.assert_batched"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#308)

#### `pub fn assert_batched( &self, predicate: impl Fn(&PushedBatch) -> bool, ) -> &QueueFake`

Assert that a batch satisfying the predicate was dispatched.

The predicate receives a [`PushedBatch`](struct.PushedBatch.md "struct laravel::queue::PushedBatch"), which reports the batch’s jobs, name, and options.

<a id="panics-8"></a>

##### [§](#panics-8)Panics

Panics when no matching batch was recorded, or if the predicate panics.

<a id="method.assert_batch_count"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#324)

#### `pub fn assert_batch_count(&self, expected: usize) -> &QueueFake`

Assert that exactly `expected` batches were dispatched, which may be zero.

<a id="panics-9"></a>

##### [§](#panics-9)Panics

Panics when the count differs.

<a id="method.assert_nothing_batched"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#339)

#### `pub fn assert_nothing_batched(&self) -> &QueueFake`

Assert that no batch was dispatched.

<a id="panics-10"></a>

##### [§](#panics-10)Panics

Panics when a batch was recorded. The message names the jobs of each recorded batch.

<a id="method.assert_nothing_pushed"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#361)

#### `pub fn assert_nothing_pushed(&self) -> &QueueFake`

Assert that this fake recorded no jobs.

A fake created with [`only`](#method.only "method laravel::queue::QueueFake::only") or [`except`](#method.except "method laravel::queue::QueueFake::except") checks only the job types it fakes.

<a id="panics-11"></a>

##### [§](#panics-11)Panics

Panics when any job was recorded, naming the recorded jobs.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-QueueFake"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#389)

### `impl Debug for QueueFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#390)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
