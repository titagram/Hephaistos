> Laravel Rust 0.1.4 · `laravel::queue::IntoBatchJob` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.IntoBatchJob.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#689)

[laravel](../index.md)::[queue](index.md)

# Trait IntoBatchJob 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#689)

``` rust
pub trait IntoBatchJob: Sealed { }
```

One job of a batch, which is either a job or a chain of jobs.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoBatchJob-for-PendingChain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#714)

### `impl IntoBatchJob for PendingChain`

<a id="impl-IntoBatchJob-for-J"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#703)

### impl\<J\> [IntoBatchJob](trait.IntoBatchJob.md) for J

where J: [Job](trait.Job.md),
