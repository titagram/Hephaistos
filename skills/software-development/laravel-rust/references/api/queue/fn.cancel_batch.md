> Laravel Rust 0.1.4 · `laravel::queue::cancel_batch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.cancel_batch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#520)

[laravel](../index.md)::[queue](index.md)

# Function cancel_batch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#520)

``` rust
pub async fn cancel_batch(id: BatchId) -> Result<(), Error>
```

Cancel a batch.

The batch skips its jobs that haven’t run yet, and its `then` callbacks never run. Its `finally` callbacks run once the jobs that are already running finish. Under a [queue fake](fn.fake.md "fn laravel::queue::fake"), this function marks a batch that the fake recorded as cancelled.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the batches table can’t be written.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside a request, a command, or an `Application::scope`.
