> Laravel Rust 0.1.4 · `laravel::testing::TestJobResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestJobResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#176)

[laravel](../index.md)::[testing](index.md)

# Struct TestJobResult 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#176)

``` rust
pub struct TestJobResult { /* private fields */ }
```

How one attempt of a job ended, with assertions.

When an assertion fails, its message names the job and says how the job actually ended. If the job failed, the message includes its error.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestJobResult"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#184)

### `impl TestJobResult`

<a id="method.chain"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#189)

#### `pub const fn chain(&self) -> &JobList`

The jobs the attempt added to its chain with [`Attempt::prepend_to_chain`](../queue/struct.Attempt.md#method.prepend_to_chain "method laravel::queue::Attempt::prepend_to_chain") and [`append_to_chain`](../queue/struct.Attempt.md#method.append_to_chain "method laravel::queue::Attempt::append_to_chain"), in the order they would run.

<a id="method.assert_chained"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#202)

#### `pub fn assert_chained<C: JobTypes>(&self) -> &Self`

Assert that the attempt added these jobs to its chain, in order.

Pass a single job type or a tuple of job types, such as `TranscribePodcast` or `(TranscribePodcast, PublishPodcast)`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the jobs added to the chain don’t match.

<a id="method.added_to_batch"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#217)

#### `pub const fn added_to_batch(&self) -> &JobList`

The jobs the attempt added to its batch with [`Attempt::add_to_batch`](../queue/struct.Attempt.md#method.add_to_batch "method laravel::queue::Attempt::add_to_batch"), in order. For a chain added to the batch, the list holds the chain’s first job.

<a id="method.assert_batch_cancelled"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#228)

#### `pub fn assert_batch_cancelled(&self) -> &Self`

Assert that the attempt cancelled its batch with [`Attempt::cancel_batch`](../queue/struct.Attempt.md#method.cancel_batch "method laravel::queue::Attempt::cancel_batch").

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the attempt didn’t cancel its batch.

<a id="method.error"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#242)

#### `pub const fn error(&self) -> Option<&Error>`

The error the job failed with, or `None` when it didn’t fail.

A job that panics also fails with an error.

<a id="method.assert_succeeded"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#260)

#### `pub fn assert_succeeded(&self) -> &Self`

Assert that the job finished, without failing, releasing itself, or deleting itself.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the job ended any other way.

<a id="method.assert_released"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#276)

#### `pub fn assert_released(&self) -> &Self`

Assert that the job released itself back to its queue, with or without a delay.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the job ended any other way.

<a id="method.assert_released_after"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#292)

#### `pub fn assert_released_after( &self, delay: impl Into<ZonedDateTimeArithmetic>, ) -> &Self`

Assert that the job released itself back to its queue with this delay.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the job ended any other way, or released itself with another delay.

<a id="method.assert_deleted"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#309)

#### `pub fn assert_deleted(&self) -> &Self`

Assert that the job deleted itself.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the job ended any other way.

<a id="method.assert_failed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#325)

#### `pub fn assert_failed(&self) -> &Self`

Assert that the job failed, whether it returned an error, panicked, or failed itself.

<a id="panics-6"></a>

##### [§](#panics-6)Panics

Panics when the job ended any other way.

<a id="method.assert_failed_with"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#342)

#### `pub fn assert_failed_with<E: StdError + Send + Sync + 'static>(&self) -> &Self`

Assert that the job failed with an error of this type, including one kept as another error’s `#[source]`.

<a id="panics-7"></a>

##### [§](#panics-7)Panics

Panics when the job didn’t fail, or failed with an error of another type.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TestJobResult"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#175)

### `impl Debug for TestJobResult`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#175)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
