> Laravel Rust 0.1.4 · `laravel::testing::TestJob` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestJob.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#91)

[laravel](../index.md)::[testing](index.md)

# Struct TestJob 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#91)

``` rust
pub struct TestJob<J> { /* private fields */ }
```

One attempt of a job, from [`RunsJobs::job`](trait.RunsJobs.md#tymethod.job "method laravel::testing::RunsJobs::job").

Await the attempt to run the job and get a [`TestJobResult`](struct.TestJobResult.md "struct laravel::testing::TestJobResult"). A job that fails or panics doesn’t fail the test, so assert how the job ended on the result.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestJob%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#98)

### impl\<J: [Job](../queue/trait.Job.md)\> [TestJob](struct.TestJob.md)\<J\>

<a id="method.attempt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#102)

#### `pub fn attempt(self, number: u32) -> Self`

Run as this attempt, as [`Attempt::number`](../queue/struct.Attempt.md#method.number "method laravel::queue::Attempt::number") reports it.

Attempts count from 1, which is the default. Passing `0` runs attempt 1.

<a id="method.in_batch"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#112)

#### `pub fn in_batch(self) -> Self`

Run as one of a batch’s jobs.

[`Attempt::batch_id`](../queue/struct.Attempt.md#method.batch_id "method laravel::queue::Attempt::batch_id") returns an ID, and the job can add jobs to its batch or cancel it. The test stores no batch, so assert those changes on the [`TestJobResult`](struct.TestJobResult.md "struct laravel::testing::TestJobResult").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TestJob%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#89)

### impl\<J: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html)\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [TestJob](struct.TestJob.md)\<J\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#89)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-TestJob%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#162)

### impl\<J: [Job](../queue/trait.Job.md)\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [TestJob](struct.TestJob.md)\<J\>

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#163)

#### `type Output = TestJobResult`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#164)

#### `type IntoFuture = Pin<Box<dyn Future<Output = TestJobResult> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#166)

#### `fn into_future(self) -> Self::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
