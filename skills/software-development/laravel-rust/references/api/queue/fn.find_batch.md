> Laravel Rust 0.1.4 · `laravel::queue::find_batch` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.find_batch.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#498)

[laravel](../index.md)::[queue](index.md)

# Function find_batch 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#498)

``` rust
pub async fn find_batch(id: BatchId) -> Result<Option<Batch>, Error>
```

Find a batch by its ID, such as to show how far along the batch is.

Returns `None` when no batch has the ID, such as after `queue:prune-batches` deleted the batch. Under a [queue fake](fn.fake.md "fn laravel::queue::fake"), this function returns a batch that the fake recorded, with every job pending.

<a id="errors"></a>

## [§](#errors)Errors

Fails when the batches table can’t be read.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside a request, a command, or an `Application::scope`.
