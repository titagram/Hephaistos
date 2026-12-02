> Laravel Rust 0.1.4 · `laravel::queue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/queue.rs#1)

[laravel](../index.md)

# Module queue 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/queue.rs#1)

Queues: jobs that run later, outside the request that dispatched them.

Some work, such as transcoding an uploaded podcast or sending a thousand emails, takes too long to do while a request waits. This module lets you push that work to a queue and run it in a worker process. To learn more, check out the [queues guide](../../manual/queues.md).

A job is a [`Queueable`](derive.Queueable.md "derive laravel::queue::Queueable") struct with [`#[job]`](attr.job.md "attr laravel::queue::job") on its `impl` block. Dispatching the job pushes it to a connection, and the connection keeps the job until a worker runs it:

``` rust
use laravel::container::Inject;
use laravel::queue::job;

#[derive(laravel::queue::Queueable)]
pub struct ProcessPodcast {
    pub podcast_id: i64,
}

#[job(
    queue = "podcasts",
    tries = 3,
    backoff = [10.seconds(), 1.minutes()],
    timeout = 2.minutes(),
)]
impl ProcessPodcast {
    async fn handle(self, audio: Inject<AudioProcessor>) -> laravel::Result<()> {
        audio.process(self.podcast_id).await
    }
}

ProcessPodcast { podcast_id: 42 }.dispatch().await?;
```

`config.queue` names the application’s connections. Each connection uses the `database`, `redis`, `sqs`, `cloud`, `sync`, or `discard` driver, or a driver that an application or package registered with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::queue::Drivers::extend"). Laravel creates a connection’s driver the first time a job is pushed to the connection or a worker starts working it.

<a id="running-jobs"></a>

## [§](#running-jobs)Running jobs

Each job runs in a fresh application context that starts with the dispatching context’s values. Values that the job adds to its context carry on to its error reports, its `failed` hook, the worker’s [events](events/index.md "mod laravel::queue::events") about the job, the callbacks the job triggers, and the next job in its chain. The job’s log lines carry a `job` span with its ID, name, connection, queue, and attempt number.

Before each run, the worker checks whether the job may still run. If the job’s `retry_for` has passed, or the job has no `retry_for` and has already run `tries` times, the worker fails the job for good without running it.

When a run fails, the worker fails the job for good if the job called [`Attempt::fail`](struct.Attempt.md#method.fail "method laravel::queue::Attempt::fail"), the job can’t be decoded, the run was the job’s last, or the run used up the job’s `max_errors`. Otherwise, the worker retries the job after the backoff for that run’s number. A release also uses up a run, so a retry after a release waits as long as it would after a failed run.

When a job fails for good, the worker removes it from its queue and stores it with the failed jobs. Then the job’s `failed` hook runs, the worker dispatches [`events::JobFailed`](events/struct.JobFailed.md "struct laravel::queue::events::JobFailed"), and the worker reports the job’s error. A job that can’t be decoded doesn’t run its `failed` hook or dispatch events.

`queue:retry` pushes a failed job back onto its queue with the same ID, all of its tries, and a fresh `retry_for`. When the retried job succeeds, its chain continues, and its batch stops counting it as failed. A retried job on an SQS FIFO queue gets a new deduplication ID.

<a id="workers"></a>

## [§](#workers)Workers

`queue:work` fails for the `sync` and `discard` connections. When a connection’s backend is unavailable, the worker reports the error and tries again, doubling its wait each time up to a minute. A worker started with `--stop-when-empty` exits with status 1 instead.

When a worker is killed, its jobs stay reserved until their reservations lapse, about a minute later. The interrupted run counts as an attempt and as an error toward `max_errors`.

`queue:restart` and `queue:pause` reach workers through the default cache store. With the `memory` store, `queue:restart` warns that other processes won’t see the restart. With the `discard` store, `queue:restart` fails. An idle worker sees a restart after its current sleep or long poll, and a worker that started after the restart ignores it. While a worker can’t read the cache, it logs a warning, keeps working, and uses the pauses it last read.

`queue:pause --all` is separate from pauses of single queues. `queue:continue --all` doesn’t resume a queue that was paused by name, and `queue:continue emails` doesn’t resume `emails` while every queue is paused. A worker started with `--stop-when-empty` stops when all of its queues are paused.

<a id="modules"></a>

## Modules

[events](events/index.md)  
Events that the queue worker dispatches as it processes jobs.

<a id="macros"></a>

## Macros

[tables](macro.tables.md)  
Define a migration’s `migrate` function to create the `database` queue driver’s tables.

<a id="structs"></a>

## Structs

[Attempt](struct.Attempt.md)  
One run of a job, with the job’s ID, where the job came from, and how many times it has run.

[Batch](struct.Batch.md)  
A snapshot of a batch at the time it was read, with its job counts and the times it was created, cancelled, and finished.

[BatchId](struct.BatchId.md)  
A batch’s unique ID, which is a time-ordered UUID.

[CallbackList](struct.CallbackList.md)  
A batch’s or chain’s callbacks, as a test sees them.

[ConnectionDefinition](struct.ConnectionDefinition.md)  
The name and configuration of the connection that a driver’s factory creates a driver for.

[Drivers](struct.Drivers.md)  
Queue driver factories, configured before the application boots.

[JobId](struct.JobId.md)  
A dispatched job’s unique ID, which is a time-ordered UUID.

[JobList](struct.JobList.md)  
The jobs waiting in a chain or a batch, as a test sees them.

[JobOptions](struct.JobOptions.md)  
A job’s queue, retries, and timeout, from the options of [`#[job(..)]`](attr.job.md "attr laravel::queue::job").

[JobTimedOut](struct.JobTimedOut.md)  
The error for a job that ran longer than its `timeout` and was stopped.

[MiddlewareGroup](struct.MiddlewareGroup.md)  
An ordered list of job middleware, where the first middleware runs first and wraps the rest.

[MissingModels](struct.MissingModels.md)  
The error for a queued job, listener, or callback that can’t run because the rows of some of its models are gone.

[Next](struct.Next.md)  
The rest of a job’s middleware, and its `handle`.

[ParseIdError](struct.ParseIdError.md)  
The error from parsing text that isn’t a UUID as a [`JobId`](struct.JobId.md "struct laravel::queue::JobId") or [`BatchId`](struct.BatchId.md "struct laravel::queue::BatchId").

[PendingBatch](struct.PendingBatch.md)  
A batch of jobs on its way to the queue.

[PendingBulk](struct.PendingBulk.md)  
Several jobs on their way to the queue together.

[PendingChain](struct.PendingChain.md)  
A chain of jobs on its way to the queue.

[PendingDispatch](struct.PendingDispatch.md)  
A job on its way to the queue.

[Pushed](struct.Pushed.md)  
A job that a [`QueueFake`](struct.QueueFake.md "struct laravel::queue::QueueFake") recorded, decoded as a worker would read it.

[PushedBatch](struct.PushedBatch.md)  
A batch that a [`QueueFake`](struct.QueueFake.md "struct laravel::queue::QueueFake") recorded, or a batch that’s a step of a chain, with its jobs, name, and options.

[QueueFake](struct.QueueFake.md)  
An active queue fake and its typed assertions.

[QueueManager](struct.QueueManager.md)  
The application’s queue connections, by name.

[QueueSizes](struct.QueueSizes.md)  
How many jobs a queue holds in each state, as [`QueueManager::sizes`](struct.QueueManager.md#method.sizes "method laravel::queue::QueueManager::sizes") reports them.

<a id="enums"></a>

## Enums

[ChainDispatched](enum.ChainDispatched.md)  
The first step dispatched by a chain.

[Failed](enum.Failed.md)  
What became of a job that failed for good, as [`ReservedJob::fail`](trait.ReservedJob.md#method.fail "method laravel::queue::ReservedJob::fail") reports it.

[Reservation](enum.Reservation.md)  
Whether a job was still a worker’s when the worker renewed, deleted, or released it, as [`ReservedJob`](trait.ReservedJob.md "trait laravel::queue::ReservedJob") reports it.

<a id="constants"></a>

## Constants

[HEARTBEAT](constant.HEARTBEAT.md)  
How often a worker renews the reservation of a job it’s running.

[LEASE](constant.LEASE.md)  
How long a reservation lasts without being renewed. A job whose worker stopped renewing it is available to other workers once its reservation lapses.

<a id="traits"></a>

## Traits

[Callback](trait.Callback.md)  
A [`Queueable`](trait.Queueable.md "trait laravel::queue::Queueable") struct with `then`, `catch`, or `finally` methods that a batch or chain calls directly, without queueing them, when it reaches each method’s point.

[Catch](trait.Catch.md)  
A callback with a `catch` method.

[ChainCatch](trait.ChainCatch.md)  
A `catch` callback that doesn’t take a `&Batch`, so a chain can call it too.

[Driver](trait.Driver.md)  
A queue backend, which stores a connection’s jobs and hands each one to a worker.

[Finally](trait.Finally.md)  
A callback with a `finally` method, which a batch calls once every one of its jobs has run.

[IntoBatchJob](trait.IntoBatchJob.md)  
One job of a batch, which is either a job or a chain of jobs.

[IntoBatchJobs](trait.IntoBatchJobs.md)  
The jobs of a batch.

[IntoJobs](trait.IntoJobs.md)  
One or more jobs to add to a chain, in order.

[IntoMiddleware](trait.IntoMiddleware.md)  
A type that a job’s `middleware` method may return.

[Job](trait.Job.md)  
A [`Queueable`](trait.Queueable.md "trait laravel::queue::Queueable") struct with a handler, which the queue keeps and runs later.

[JobResult](trait.JobResult.md)  
A return type that a job’s `handle` and `failed` methods and a callback’s methods support.

[JobTypes](trait.JobTypes.md)  
A job type or a tuple of job types that names a chain, such as `TranscribePodcast` or `(ShipOrder, RecordShipment)`.

[Middleware](trait.Middleware.md)  
Code that runs around a job’s `handle`, such as a check that decides whether the job runs now.

[Queueable](trait.Queueable.md)  
A [job](trait.Job.md "trait laravel::queue::Job"), a [queued listener](../event/trait.QueuedListener.md)’s event, or a [callback](trait.Callback.md "trait laravel::queue::Callback") that the queue can store until a worker runs it.

[ReservedJob](trait.ReservedJob.md)  
One reservation of a job, which a worker runs and then settles.

[Then](trait.Then.md)  
A callback with a `then` method, which a batch calls once every one of its jobs has succeeded.

<a id="functions"></a>

## Functions

[batch](fn.batch.md)  
Dispatch jobs as a batch and call its callbacks once they’ve all run.

[bulk](fn.bulk.md)  
Push several jobs at once.

[cancel_batch](fn.cancel_batch.md)  
Cancel a batch.

[chain](fn.chain.md)  
Chain jobs so that each one runs after the one before it succeeds.

[dispatch](fn.dispatch.md)  
Dispatch a job to its queue.

[dispatch_sync](fn.dispatch_sync.md)  
Run a job immediately in this process instead of queueing it.

[fake](fn.fake.md)  
Record this application’s dispatched jobs without pushing or running them.

[find_batch](fn.find_batch.md)  
Find a batch by its ID, such as to show how far along the batch is.

[manager](fn.manager.md)  
Resolve the application’s queue manager from its context.

<a id="attributes"></a>

## Attribute Macros

[callback](attr.callback.md)  
Make a [`Queueable`](derive.Queueable.md "derive laravel::queue::Queueable") struct a batch or chain [`Callback`](trait.Callback.md "trait laravel::queue::Callback").

[job](attr.job.md)  
Make a [`Queueable`](derive.Queueable.md "derive laravel::queue::Queueable") struct a queued job.

[middleware](attr.middleware.md)  
Turn an async function into a job [`Middleware`](trait.Middleware.md "trait laravel::queue::Middleware") struct with the function’s name.

<a id="derives"></a>

## Derive Macros

[Queueable](derive.Queueable.md)  
Implement [`Queueable`](trait.Queueable.md "trait laravel::queue::Queueable") so that the queue can store the struct, with its model fields stored as keys.
