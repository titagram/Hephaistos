> Laravel Rust 0.1.4 · `laravel::queue::Queueable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/trait.Queueable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#28)

[laravel](../index.md)::[queue](index.md)

# Trait Queueable 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/queueable.rs#28)

``` rust
pub trait Queueable:
    Sized
    + Send
    + Sync
    + 'static { }
```

A [job](trait.Job.md "trait laravel::queue::Job"), a [queued listener](../event/trait.QueuedListener.md)’s event, or a [callback](trait.Callback.md "trait laravel::queue::Callback") that the queue can store until a worker runs it.

Derive this trait with [`#[derive(Queueable)]`](derive.Queueable.md "derive laravel::queue::Queueable"). When a field’s type is a model, an `Option` of a model, or a `Vec` of models, the queue stores the models’ keys, and the worker reads the rows again before the job runs. The queue stores every other field as JSON, so the field’s type must implement `Serialize` and `Deserialize`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Queueable-for-Queued%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#163)

### impl\<L\> [Queueable](trait.Queueable.md) for [Queued](../event/struct.Queued.md)\<L\>

where L: [QueuedListener](../event/trait.QueuedListener.md),

<a id="impl-Queueable-for-Created%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/models.rs#118)

### impl\<M\> [Queueable](trait.Queueable.md) for [Created](../model/struct.Created.md)\<M\>

where M: [Model](../model/trait.Model.md),

Stored as `{"model": 42}`, and restored by reading the row again.

<a id="impl-Queueable-for-Deleted%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/models.rs#190)

### impl\<M\> [Queueable](trait.Queueable.md) for [Deleted](../model/struct.Deleted.md)\<M\>

where M: [Model](../model/trait.Model.md) + [__RowIsGone](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/queue/models/trait.__RowIsGone.html),

<a id="impl-Queueable-for-Updated%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/models.rs#141)

### impl\<M\> [Queueable](trait.Queueable.md) for [Updated](../model/struct.Updated.md)\<M\>

where M: [Model](../model/trait.Model.md),

Stored as `{"model": 42, "changes": ["email", "updated_at"]}`, with the names of the changed columns but not their values. The worker reads the row again.
