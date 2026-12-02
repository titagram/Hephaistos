> Laravel Rust 0.1.4 · `laravel::queue::JobTypes` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.JobTypes.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#654)

[laravel](../index.md)::[queue](index.md)

# Trait JobTypes 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#654)

``` rust
pub trait JobTypes { }
```

A job type or a tuple of job types that names a chain, such as `TranscribePodcast` or `(ShipOrder, RecordShipment)`.

[`QueueFake::assert_chained`](struct.QueueFake.md#method.assert_chained "method laravel::queue::QueueFake::assert_chained") and the test job chain assertions accept this trait.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#683)

### impl\<A, B, C, D, E, F, G, H\> [JobTypes](trait.JobTypes.md) for [(A, B, C, D, E, F, G, H)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md), G: [Job](trait.Job.md), H: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#682)

### impl\<A, B, C, D, E, F, G\> [JobTypes](trait.JobTypes.md) for [(A, B, C, D, E, F, G)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md), G: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#681)

### impl\<A, B, C, D, E, F\> [JobTypes](trait.JobTypes.md) for [(A, B, C, D, E, F)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md), F: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#680)

### impl\<A, B, C, D, E\> [JobTypes](trait.JobTypes.md) for [(A, B, C, D, E)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md), E: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#679)

### impl\<A, B, C, D\> [JobTypes](trait.JobTypes.md) for [(A, B, C, D)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md), D: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#678)

### impl\<A, B, C\> [JobTypes](trait.JobTypes.md) for [(A, B, C)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md), C: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#677)

### impl\<A, B\> [JobTypes](trait.JobTypes.md) for [(A, B)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md), B: [Job](trait.Job.md),

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#676)

### impl\<A\> [JobTypes](trait.JobTypes.md) for [(A,)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)

where A: [Job](trait.Job.md),

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-JobTypes-for-J"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#660)

### impl\<J\> [JobTypes](trait.JobTypes.md) for J

where J: [Job](trait.Job.md),
