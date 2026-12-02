> Laravel Rust 0.1.4 · `laravel::event::Queued` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/struct.Queued.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#124)

[laravel](../index.md)::[event](index.md)

# Struct Queued 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#124)

``` rust
pub struct Queued<L>where
    L: QueuedListener,{ /* private fields */ }
```

The job that a [queued listener](trait.QueuedListener.md "trait laravel::event::QueuedListener") pushes, which holds the event until a worker runs the listener.

`Queued<L>` dereferences to the event, so queue fake assertions and [`app.job(..)`](../testing/trait.RunsJobs.md#tymethod.job) can read the event’s fields directly:

``` rust
use laravel::event::{Event, Queued, listener};

#[listener(queued)]
async fn send_receipt(event: Event<OrderPlaced>) {}

let queue = laravel::queue::fake();
// ...
queue.assert_pushed_where::<Queued<send_receipt>>(|job| job.order_id == 42);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Queued%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#128)

### impl\<L\> [Queued](struct.Queued.md)\<L\>

where L: [QueuedListener](trait.QueuedListener.md),

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#131)

#### `pub fn new(event: <L as QueuedListener>::Event) -> Queued<L>`

Create the listener’s job for this event, such as to run the job with [`app.job(..)`](../testing/trait.RunsJobs.md#tymethod.job) in a test.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Queued%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#146)

### impl\<L\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Queued](struct.Queued.md)\<L\>

where L: [QueuedListener](trait.QueuedListener.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#147)

#### `fn clone(&self) -> Queued<L>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Queued%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#154)

### impl\<L\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Queued](struct.Queued.md)\<L\>

where L: [QueuedListener](trait.QueuedListener.md), \<L as [QueuedListener](trait.QueuedListener.md)\>::[Event](trait.QueuedListener.md#associatedtype.Event): [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#158)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-Queued%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#138)

### impl\<L\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Queued](struct.Queued.md)\<L\>

where L: [QueuedListener](trait.QueuedListener.md),

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#139)

#### `type Target = <L as QueuedListener>::Event`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#141)

#### `fn deref(&self) -> &<L as QueuedListener>::Event`

Dereferences the value.

<a id="impl-Job-for-Queued%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#177)

### impl\<L\> [Job](../queue/trait.Job.md) for [Queued](struct.Queued.md)\<L\>

where L: [QueuedListener](trait.QueuedListener.md),

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#178)

#### `const NAME: &'static str = L::NAME`

The name that the queue stores the job under and finds it by. [Read more](../queue/trait.Job.md#associatedconstant.NAME)

<a id="method.options"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#180)

#### `fn options() -> JobOptions`

The job’s queue, retries, and timeout. Defaults to [`JobOptions::new`](../queue/struct.JobOptions.md#method.new "associated function laravel::queue::JobOptions::new").

<a id="method.middleware"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#184)

#### `fn middleware(&self) -> MiddlewareGroup`

The middleware that wraps `handle` on each attempt, with the first middleware outermost. [Read more](../queue/trait.Job.md#method.middleware)

<a id="method.debounce_id"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#188)

#### `fn debounce_id(&self) -> String`

The ID that tells this job’s debounced dispatches apart. [Read more](../queue/trait.Job.md#method.debounce_id)

<a id="method.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#192)

#### `fn handle( self, attempt: &Attempt, ) -> impl Future<Output = Result<(), Error>> + Send`

Run the job. [Read more](../queue/trait.Job.md#tymethod.handle)

<a id="method.failed"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#196)

#### `fn failed( self, error: &Error, attempt: &Attempt, ) -> impl Future<Output = Result<(), Error>> + Send`

Clean up after the job has failed for good. [Read more](../queue/trait.Job.md#method.failed)

<a id="impl-Queueable-for-Queued%3CL%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/queued.rs#163)

### impl\<L\> [Queueable](../queue/trait.Queueable.md) for [Queued](struct.Queued.md)\<L\>

where L: [QueuedListener](trait.QueuedListener.md),
