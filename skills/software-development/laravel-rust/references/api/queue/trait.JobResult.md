> Laravel Rust 0.1.4 · `laravel::queue::JobResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.JobResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#283)

[laravel](../index.md)::[queue](index.md)

# Trait JobResult 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#283)

``` rust
pub trait JobResult: Result { }
```

A return type that a job’s `handle` and `failed` methods and a callback’s methods support.

The supported types are `()` and `laravel::Result<()>`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-JobResult-for-()"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#289)

### `impl JobResult for ()`

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/job.rs#295)

### `impl JobResult for Result<(), Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
