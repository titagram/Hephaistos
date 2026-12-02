> Laravel Rust 0.1.4 · `laravel::queue::IntoJobs` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.IntoJobs.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#120)

[laravel](../index.md)::[queue](index.md)

# Trait IntoJobs 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#120)

``` rust
pub trait IntoJobs<Kind = ()>: Sealed<Kind> { }
```

One or more jobs to add to a chain, in order.

The jobs are a job, a tuple of jobs of any types, an iterable of jobs of one type, or a batch. An iterable is consumed and encoded immediately. [`queue::chain`](fn.chain.md "fn laravel::queue::chain"), [`PendingChain::then`](struct.PendingChain.md#method.then "method laravel::queue::PendingChain::then"), [`Attempt::prepend_to_chain`](struct.Attempt.md#method.prepend_to_chain "method laravel::queue::Attempt::prepend_to_chain"), and [`Attempt::append_to_chain`](struct.Attempt.md#method.append_to_chain "method laravel::queue::Attempt::append_to_chain") all accept this trait. A generic helper forwards the inferred `Kind` with a bound such as `impl IntoJobs<Kind>`.

``` rust
use laravel::queue;

queue::chain((ShipOrder { id }, RecordShipment { id }))
    .then(buyers.into_iter().map(|id| NotifyBuyer { id }))
    .await?;
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#172)

### impl\<A, B, C, D, E, F, G, H, I, K, L, M\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D, E, F, G, H, I, K, L, M)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md), G: [Job](trait.Job.md), H: [Job](trait.Job.md), I: [Job](trait.Job.md), K: [Job](trait.Job.md), L: [Job](trait.Job.md), M: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#171)

### impl\<A, B, C, D, E, F, G, H, I, K, L\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D, E, F, G, H, I, K, L)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md), G: [Job](trait.Job.md), H: [Job](trait.Job.md), I: [Job](trait.Job.md), K: [Job](trait.Job.md), L: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#170)

### impl\<A, B, C, D, E, F, G, H, I, K\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D, E, F, G, H, I, K)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md), G: [Job](trait.Job.md), H: [Job](trait.Job.md), I: [Job](trait.Job.md), K: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#169)

### impl\<A, B, C, D, E, F, G, H, I\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D, E, F, G, H, I)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md), G: [Job](trait.Job.md), H: [Job](trait.Job.md), I: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#168)

### impl\<A, B, C, D, E, F, G, H\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md), G: [Job](trait.Job.md), H: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#167)

### impl\<A, B, C, D, E, F, G\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md), G: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#166)

### impl\<A, B, C, D, E, F\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#165)

### impl\<A, B, C, D, E\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#164)

### impl\<A, B, C, D\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#163)

### impl\<A, B, C\> [IntoJobs](trait.IntoJobs.md) for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#162)

### impl\<A, B\> [IntoJobs](trait.IntoJobs.md) for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#161)

### impl\<A\> [IntoJobs](trait.IntoJobs.md) for [(A,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoJobs-for-PendingBatch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/batch.rs#913)

### `impl IntoJobs for PendingBatch`

A batch can be a step of a chain, and the chain continues once every job of the batch has run.

<a id="impl-IntoJobs-for-J"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/chain.rs#128)

### impl\<J\> [IntoJobs](trait.IntoJobs.md) for J

where J: [Job](trait.Job.md),
