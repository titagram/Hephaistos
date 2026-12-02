> Laravel Rust 0.1.4 · `laravel::testing::TestCallback` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/struct.TestCallback.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#408)

[laravel](../index.md)::[testing](index.md)

# Struct TestCallback 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#408)

``` rust
pub struct TestCallback<C> { /* private fields */ }
```

A [callback](../queue/attr.callback.md "attr laravel::queue::callback") to call in a test, from [`RunsJobs::callback`](trait.RunsJobs.md#tymethod.callback "method laravel::testing::RunsJobs::callback").

Await [`then`](#method.then "method laravel::testing::TestCallback::then"), [`catch`](#method.catch "method laravel::testing::TestCallback::catch"), or [`finally`](#method.finally "method laravel::testing::TestCallback::finally") to call that method in a fresh context of the application, as a worker would, and get the callback’s result. The callback is encoded to its payload and decoded again, as it would be when stored with a batch, so it reads its models again from the database.

The method receives a `&Batch` that isn’t stored. By default, the batch has one job. For `then` and `finally`, that job succeeded and the batch is finished. For `catch`, the job failed. The other methods of this type change the batch’s name, counts, and cancellation.

``` rust
use laravel::queue::{Batch, callback};
use laravel::testing::RunsJobs;

#[derive(laravel::queue::Queueable)]
struct ImportFinished { import_id: i64 }

#[callback]
impl ImportFinished {
    async fn finally(self, batch: &Batch) -> laravel::Result<()> {
        if batch.has_failures() {
            return Err(laravel::abort_with(500, "the import has failures"));
        }
        Ok(())
    }
}

let app = laravel::Application::configure()
    .replace_env(laravel::config::Env::default())
    .create();
laravel::testing::__run(async {
    app.callback(ImportFinished { import_id: 7 }).finally().await.unwrap();
    app.callback(ImportFinished { import_id: 7 })
        .total_jobs(3)
        .failed_jobs(1)
        .finally()
        .await
        .unwrap_err();
});
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-TestCallback%3CC%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#423)

### impl\<C: [Callback](../queue/trait.Callback.md)\> [TestCallback](struct.TestCallback.md)\<C\>

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#425)

#### `pub fn name(self, name: impl Into<String>) -> Self`

Name the batch, as [`Batch::name`](../queue/struct.Batch.md#method.name "method laravel::queue::Batch::name") reports it.

<a id="method.total_jobs"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#431)

#### `pub const fn total_jobs(self, jobs: u64) -> Self`

Give the batch this many jobs. The default is 1.

<a id="method.pending_jobs"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#440)

#### `pub const fn pending_jobs(self, jobs: u64) -> Self`

Leave this many of the batch’s jobs pending.

As in a stored batch, the pending count includes the failed jobs. The default is the number of failed jobs, which makes the batch finished.

<a id="method.failed_jobs"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#447)

#### `pub const fn failed_jobs(self, jobs: u64) -> Self`

Count this many of the batch’s jobs as failed. The default is 1 for `catch`, and 0 for `then` and `finally`.

<a id="method.cancelled"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#453)

#### `pub const fn cancelled(self) -> Self`

Mark the batch as cancelled.

<a id="impl-TestCallback%3CC%3E-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#499)

### impl\<C: [Then](../queue/trait.Then.md)\> [TestCallback](struct.TestCallback.md)\<C\>

<a id="method.then"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#506)

#### `pub fn then(self) -> impl Future<Output = Result<()>> + Send`

Call the callback’s `then`, as a worker does when every job of a batch succeeded.

<a id="errors"></a>

##### [§](#errors)Errors

Returns the callback’s error, an error for a panic in the callback, or an error encoding the callback.

<a id="impl-TestCallback%3CC%3E-2"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#511)

### impl\<C: [Catch](../queue/trait.Catch.md)\> [TestCallback](struct.TestCallback.md)\<C\>

<a id="method.catch"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#519)

#### `pub fn catch( self, error: impl Into<Error>, ) -> impl Future<Output = Result<()>> + Send`

Call the callback’s `catch` with `error`, as a worker does when a job fails and has no tries left.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns the callback’s error, an error for a panic in the callback, or an error encoding the callback.

<a id="impl-TestCallback%3CC%3E-3"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#524)

### impl\<C: [Finally](../queue/trait.Finally.md)\> [TestCallback](struct.TestCallback.md)\<C\>

<a id="method.finally"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#531)

#### `pub fn finally(self) -> impl Future<Output = Result<()>> + Send`

Call the callback’s `finally`, as a worker does when every job of a batch has run.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns the callback’s error, an error for a panic in the callback, or an error encoding the callback.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-TestCallback%3CC%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#406)

### impl\<C: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html)\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [TestCallback](struct.TestCallback.md)\<C\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#406)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
