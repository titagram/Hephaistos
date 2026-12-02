> Laravel Rust 0.1.4 · `laravel::event::QueuedListener` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/trait.QueuedListener.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#30)

[laravel](../index.md)::[event](index.md)

# Trait QueuedListener 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#30)

``` rust
pub trait QueuedListener:
    Send
    + Sync
    + 'static {
    type Event: Queueable;

    const NAME: &'static str;

    // Required method
    fn handle(
        event: Event<Self::Event>,
        attempt: &Attempt,
    ) -> impl Future<Output = Result<(), Error>> + Send;

    // Provided methods
    fn options() -> JobOptions { ... }
    fn connection() -> Option<&'static str> { ... }
    fn delay() -> Option<Moment> { ... }
    fn should_queue(event: &Self::Event) -> bool { ... }
    fn middleware(event: &Self::Event) -> MiddlewareGroup { ... }
    fn debounce_id(event: &Self::Event) -> String { ... }
    fn failed(
        event: Event<Self::Event>,
        error: &Error,
        attempt: &Attempt,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
}
```

A listener that a queue worker runs, instead of the dispatch that raised its event.

[`#[listener(queued)]`](attr.listener.md "attr laravel::event::listener") implements this trait for an async function, or for an `impl` block with a `handle` function. Dispatching the event pushes a [`Queued`](struct.Queued.md "struct laravel::event::Queued") job that holds the event, and a worker later runs [`handle`](#tymethod.handle "associated function laravel::event::QueuedListener::handle") with a copy of the event restored from the queue. The event derives [`Queueable`](../queue/derive.Queueable.md "derive laravel::queue::Queueable"), so the queue stores its model fields as their keys. [`Created<M>`](../model/struct.Created.md "struct laravel::model::Created") and [`Updated<M>`](../model/struct.Updated.md "struct laravel::model::Updated") are queueable too.

If the connection can’t accept the job, the dispatch returns the connection’s error. On the `sync` connection, the listener runs during the dispatch, and the listener’s error fails the dispatch. Inside a database transaction, the job waits for the commit, so the transaction returns these errors as an [`AfterCommitError`](../db/struct.AfterCommitError.md "struct laravel::db::AfterCommitError") instead.

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#38)

#### `const NAME: &'static str`

The name the queue stores the listener’s job under.

`#[listener(queued)]` sets the name to the listener’s path, unless its `name = ".."` option gives another name.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Event"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#32)

#### `type Event: Queueable`

The event this listener handles.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#91)

#### `fn handle( event: Event<Self::Event>, attempt: &Attempt, ) -> impl Future<Output = Result<(), Error>> + Send`

Handle the event on the worker.

An error fails the attempt. The worker then retries the job or fails it for good, as it does for any other job.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.options"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#42)

#### `fn options() -> JobOptions`

The job’s queue, retries, and timeout. Defaults to [`JobOptions::new`](../queue/struct.JobOptions.md#method.new "associated function laravel::queue::JobOptions::new").

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#48)

#### `fn connection() -> Option<&'static str>`

The connection to push the job to, or `None` for the default connection.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#55)

#### `fn delay() -> Option<Moment>`

How long the job waits after it’s pushed before a worker may run it, or `None` to run it as soon as a worker is free.

<a id="method.should_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#64)

#### `fn should_queue(event: &Self::Event) -> bool`

Whether to queue the listener for this event.

When this function returns `false`, the listener doesn’t run. The function runs before the job is pushed, so inside a database transaction it runs once the transaction commits.

<a id="method.middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#72)

#### `fn middleware(event: &Self::Event) -> MiddlewareGroup`

The middleware that wraps `handle` on each attempt, with the first middleware outermost. Defaults to no middleware.

<a id="method.debounce_id"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#82)

#### `fn debounce_id(event: &Self::Event) -> String`

The ID that tells this listener’s debounced jobs apart when its options set `debounce_for`.

[`Job::debounce_id`](../queue/trait.Job.md#method.debounce_id "method laravel::queue::Job::debounce_id") describes how the ID works. Defaults to an empty ID, so every job of the listener shares one ID.

<a id="method.failed"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#96)

#### `fn failed( event: Event<Self::Event>, error: &Error, attempt: &Attempt, ) -> impl Future<Output = Result<(), Error>> + Send`

Clean up after the job has failed for good.

The function receives a copy of the event restored from the queue.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
