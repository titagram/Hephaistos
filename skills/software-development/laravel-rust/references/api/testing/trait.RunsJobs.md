> Laravel Rust 0.1.4 · `laravel::testing::RunsJobs` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/trait.RunsJobs.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#53)

[laravel](../index.md)::[testing](index.md)

# Trait RunsJobs 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#53)

``` rust
pub trait RunsJobs {
    // Required methods
    fn job<J: Job>(&self, job: J) -> TestJob<J>;
    fn callback<C: Callback>(&self, callback: C) -> TestCallback<C>;
}
```

Runs one attempt of a queued job, or one method of a batch callback, in the test’s process, without a queue or a worker.

[`job`](#tymethod.job "method laravel::testing::RunsJobs::job") returns a [`TestJob`](struct.TestJob.md "struct laravel::testing::TestJob") and [`callback`](#tymethod.callback "method laravel::testing::RunsJobs::callback") returns a [`TestCallback`](struct.TestCallback.md "struct laravel::testing::TestCallback"). Await either one to run it.

The job is encoded to its payload and decoded again, as it would be for a worker, so it reads its models again from the database. It runs in a fresh context of the application. When the job fails, its `failed` hook doesn’t run. When the job succeeds, the jobs it added to its chain aren’t dispatched, and [`TestJobResult::chain`](struct.TestJobResult.md#method.chain "method laravel::testing::TestJobResult::chain") lists them instead. A job run [`in_batch`](struct.TestJob.md#method.in_batch "method laravel::testing::TestJob::in_batch") doesn’t change a stored batch either, and [`TestJobResult::added_to_batch`](struct.TestJobResult.md#method.added_to_batch "method laravel::testing::TestJobResult::added_to_batch") lists the jobs it added.

``` rust
use laravel::queue::{Attempt, job};
use laravel::testing::RunsJobs;
use laravel::time::ToSpan;

#[derive(laravel::queue::Queueable)]
struct ProcessPodcast { podcast_id: i64 }

#[job(tries = 3)]
impl ProcessPodcast {
    async fn handle(self, attempt: &Attempt) {
        if attempt.number() < 3 {
            attempt.release(30.seconds());
        }
    }
}

let app = laravel::Application::configure()
    .replace_env(laravel::config::Env::default())
    .create();
laravel::testing::__run(async {
    app.job(ProcessPodcast { podcast_id: 42 }).await.assert_released_after(30.seconds());
    app.job(ProcessPodcast { podcast_id: 42 }).attempt(3).await.assert_succeeded();
});
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.job"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#56)

#### `fn job<J: Job>(&self, job: J) -> TestJob<J>`

Run one attempt of `job`. The attempt is the job’s first unless [`TestJob::attempt`](struct.TestJob.md#method.attempt "method laravel::testing::TestJob::attempt") sets another number.

<a id="tymethod.callback"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#63)

#### `fn callback<C: Callback>(&self, callback: C) -> TestCallback<C>`

Prepare a call to one of `callback`’s methods, as a worker makes when a batch or chain reaches that point.

The method receives a batch that exists only for the test. [`TestCallback`](struct.TestCallback.md "struct laravel::testing::TestCallback") sets the batch’s counts and chooses the method to call.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-RunsJobs-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#66)

### `impl RunsJobs for Application`
