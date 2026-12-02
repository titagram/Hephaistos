> Laravel Rust 0.1.4 · `laravel::queue::IntoBatchJobs` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.IntoBatchJobs.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#682)

[laravel](../index.md)::[queue](index.md)

# Trait IntoBatchJobs 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#682)

``` rust
pub trait IntoBatchJobs<Kind = ()>: Sealed<Kind> { }
```

The jobs of a batch.

The jobs are a job or chain, a tuple of jobs and chains of any types, or an iterable of jobs or chains of one type. An iterable is consumed and encoded immediately. [`queue::batch`](fn.batch.md "fn laravel::queue::batch") and [`Attempt::add_to_batch`](struct.Attempt.md#method.add_to_batch "method laravel::queue::Attempt::add_to_batch") accept this trait. A generic helper forwards the inferred `Kind` with a bound such as `impl IntoBatchJobs<Kind>`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#765)

### impl\<A, B, C, D, E, F, G, H, I, K, L, M\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D, E, F, G, H, I, K, L, M)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md), E: [IntoBatchJob](trait.IntoBatchJob.md), F: [IntoBatchJob](trait.IntoBatchJob.md), G: [IntoBatchJob](trait.IntoBatchJob.md), H: [IntoBatchJob](trait.IntoBatchJob.md), I: [IntoBatchJob](trait.IntoBatchJob.md), K: [IntoBatchJob](trait.IntoBatchJob.md), L: [IntoBatchJob](trait.IntoBatchJob.md), M: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#764)

### impl\<A, B, C, D, E, F, G, H, I, K, L\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D, E, F, G, H, I, K, L)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md), E: [IntoBatchJob](trait.IntoBatchJob.md), F: [IntoBatchJob](trait.IntoBatchJob.md), G: [IntoBatchJob](trait.IntoBatchJob.md), H: [IntoBatchJob](trait.IntoBatchJob.md), I: [IntoBatchJob](trait.IntoBatchJob.md), K: [IntoBatchJob](trait.IntoBatchJob.md), L: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#763)

### impl\<A, B, C, D, E, F, G, H, I, K\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D, E, F, G, H, I, K)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md), E: [IntoBatchJob](trait.IntoBatchJob.md), F: [IntoBatchJob](trait.IntoBatchJob.md), G: [IntoBatchJob](trait.IntoBatchJob.md), H: [IntoBatchJob](trait.IntoBatchJob.md), I: [IntoBatchJob](trait.IntoBatchJob.md), K: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#762)

### impl\<A, B, C, D, E, F, G, H, I\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D, E, F, G, H, I)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md), E: [IntoBatchJob](trait.IntoBatchJob.md), F: [IntoBatchJob](trait.IntoBatchJob.md), G: [IntoBatchJob](trait.IntoBatchJob.md), H: [IntoBatchJob](trait.IntoBatchJob.md), I: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#761)

### impl\<A, B, C, D, E, F, G, H\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md), E: [IntoBatchJob](trait.IntoBatchJob.md), F: [IntoBatchJob](trait.IntoBatchJob.md), G: [IntoBatchJob](trait.IntoBatchJob.md), H: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#760)

### impl\<A, B, C, D, E, F, G\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md), E: [IntoBatchJob](trait.IntoBatchJob.md), F: [IntoBatchJob](trait.IntoBatchJob.md), G: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#759)

### impl\<A, B, C, D, E, F\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md), E: [IntoBatchJob](trait.IntoBatchJob.md), F: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#758)

### impl\<A, B, C, D, E\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md), E: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#757)

### impl\<A, B, C, D\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md), D: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#756)

### impl\<A, B, C\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md), C: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#755)

### impl\<A, B\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md), B: [IntoBatchJob](trait.IntoBatchJob.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#754)

### impl\<A\> [IntoBatchJobs](trait.IntoBatchJobs.md) for [(A,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [IntoBatchJob](trait.IntoBatchJob.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoBatchJobs-for-PendingChain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#726)

### `impl IntoBatchJobs for PendingChain`

<a id="impl-IntoBatchJobs-for-J"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#720)

### impl\<J\> [IntoBatchJobs](trait.IntoBatchJobs.md) for J

where J: [Job](trait.Job.md),
