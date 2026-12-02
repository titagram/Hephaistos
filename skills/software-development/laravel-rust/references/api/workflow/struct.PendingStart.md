> Laravel Rust 0.1.4 · `laravel::workflow::PendingStart` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.PendingStart.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#44)

[laravel](../index.md)::[workflow](index.md)

# Struct PendingStart 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#44)

``` rust
pub struct PendingStart<W, S = RunId> { /* private fields */ }
```

A run that hasn’t been saved yet, built by [`Workflow::start`](trait.Workflow.md#method.start "method laravel::workflow::Workflow::start").

Choose where the run’s jobs go, then await the start to save the run and queue its first advance. Awaiting returns the run’s [`RunId`](struct.RunId.md "struct laravel::workflow::RunId"), or a [`Started`](enum.Started.md "enum laravel::workflow::Started") after [`unique`](#method.unique "method laravel::workflow::PendingStart::unique"). The run keeps its connection and queue for its whole life. Inside a database transaction, the start saves and queues the run when the transaction commits, and does nothing if the transaction rolls back, as a [dispatch](../queue/struct.PendingDispatch.md "struct laravel::queue::PendingDispatch") does.

``` rust
use laravel::time::ToSpan;

let run_id = OnboardUser { user_id: 42 }
    .start()
    .on_connection("redis")
    .on_queue("workflows")
    .delay(1.hours())
    .attribute("plan", "pro")
    .await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PendingStart%3CW%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#82)

### impl\<W\> [PendingStart](struct.PendingStart.md)\<W\>

where W: [Workflow](trait.Workflow.md),

<a id="method.unique"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#123)

#### `pub fn unique(self, key: impl Into<String>) -> PendingStart<W, Started>`

Start the run only if no unfinished run holds `key`, such as `orders.42`.

This way, a request sent twice starts one run. A run holds its key until it completes, fails, or is cancelled. Awaiting returns a [`Started`](enum.Started.md "enum laravel::workflow::Started"), which tells a new run apart from the run that already holds the key:

``` rust
use laravel::workflow::Started;

let started = ApproveExpense { expense_id }
    .start()
    .unique(format!("expenses.{expense_id}"))
    .await?;

if let Started::Existing(run_id) = started {
    tracing::info!(%run_id, "the expense is already waiting for approval");
}
```

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#139)

### impl\<W, S\> [PendingStart](struct.PendingStart.md)\<W, S\>

where W: [Workflow](trait.Workflow.md),

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#141)

#### `pub fn on_connection(self, connection: impl Into<String>) -> PendingStart<W, S>`

Send the run’s jobs to this queue connection instead of the default connection.

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#147)

#### `pub fn on_queue(self, queue: impl Into<String>) -> PendingStart<W, S>`

Send the run’s jobs to this queue instead of the queue the workflow or connection chooses.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#154)

#### `pub fn delay(self, delay: impl Into<Moment>) -> PendingStart<W, S>`

Start the run later, after a span such as `1.hours()`, or at a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp").

<a id="method.attribute"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#162)

#### `pub fn attribute( self, name: impl Into<String>, value: impl Into<String>, ) -> PendingStart<W, S>`

Label the run, such as with its tenant, so `workflow:list --attribute tenant=acme` finds it.

The workflow may change its labels with [`Run::set_attribute`](struct.Run.md#method.set_attribute "method laravel::workflow::Run::set_attribute").

<a id="method.claim"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#190)

#### `pub fn claim(self, token: impl AsRef<str>) -> PendingStart<W, S>`

Make the run own `token` from its start, so the values that [`workflow::resume`](fn.resume.md "fn laravel::workflow::resume") gives the token before the run reaches its wait are kept for the run.

For example, a step might ask a payment gateway to charge a card, and the gateway’s webhook might arrive before the step returns. Without the claim, no run owns the token until the run reaches [`wait_for`](struct.Run.md#method.wait_for "method laravel::workflow::Run::wait_for"), so the webhook’s resume finds no run:

``` rust
let run_id = ChargeOrder { order_id }
    .start()
    .claim(format!("orders.{order_id}.charged"))
    .await?;
```

Awaiting the start fails if an unfinished run already owns the token, with an error that names that run. You may call `claim` once for each token.

<a id="method.purge_when_finished"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#201)

#### `pub fn purge_when_finished(self) -> PendingStart<W, S>`

Delete the run’s data when it completes, fails, or is cancelled.

The store deletes the run’s input, output, and error, and its steps’ outputs and errors. The run keeps its ID, status, attributes, and its steps’ names and times, so `workflow:list` still shows it, but a failed run can’t be retried. Use it for a run that handles data you must not keep, such as bank details.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#42)

### impl\<W, S\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [PendingStart](struct.PendingStart.md)\<W, S\>

where W: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html), S: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#42)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-PendingStart%3CW%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#274)

### impl\<W\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingStart](struct.PendingStart.md)\<W\>

where W: [Workflow](trait.Workflow.md),

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#275)

#### `type Output = Result<RunId, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#276)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<RunId, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#278)

#### `fn into_future(self) -> <PendingStart<W> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#283)

### impl\<W\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [PendingStart](struct.PendingStart.md)\<W, [Started](enum.Started.md)\>

where W: [Workflow](trait.Workflow.md),

<a id="associatedtype.Output-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#284)

#### `type Output = Result<Started, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#285)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<Started, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future-1"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/start.rs#287)

#### `fn into_future(self) -> <PendingStart<W, Started> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
