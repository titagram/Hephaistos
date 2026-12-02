> Laravel Rust 0.1.4 · `laravel::task` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/task.rs#1)

[laravel](../index.md)

# Module task 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/task.rs#1)

Concurrent operations and tasks that keep the application’s context and tracing span.

A handler that calls two services can wait for both at once, and a request that records analytics doesn’t need to wait for the write. A task started with Tokio directly loses the application context, so `resolve`, `config`, and `once` panic inside it. The functions in this module carry the context and tracing span into the task. The [concurrency guide](../../manual/tasks.md) walks through each one.

Use [`join!`](https://docs.rs/laravel-rust/0.1.4/laravel/task/macro.join.html "macro laravel::task::join") or [`try_join!`](https://docs.rs/laravel-rust/0.1.4/laravel/task/macro.try_join.html "macro laravel::task::try_join") for concurrent work within the calling task, [`map`](fn.map.md "fn laravel::task::map") to run an operation across a collection with bounded concurrency, [`select!`](https://docs.rs/laravel-rust/0.1.4/laravel/task/macro.select.html "macro laravel::task::select") to wait for whichever of several operations finishes first, [`timeout`](fn.timeout.md "fn laravel::task::timeout") to give an operation a time limit, and [`sleep`](fn.sleep.md "fn laravel::task::sleep") to pause. Use [`spawn`](fn.spawn.md "fn laravel::task::spawn") for an independently scheduled task, [`spawn_blocking`](fn.spawn_blocking.md "fn laravel::task::spawn_blocking") for synchronous work, [`background`](fn.background.md "fn laravel::task::background") for best-effort work that the application’s shutdown waits for, and [`Ticks`](struct.Ticks.md "struct laravel::task::Ticks") for work that repeats while the server or a queue worker runs.

``` rust
use laravel::task;

let (profile, orders) = task::try_join!(profile(user_id), orders(user_id))?;
```

<a id="macros"></a>

## Macros

[join](https://docs.rs/laravel-rust/0.1.4/laravel/task/macro.join.html)  
Waits on multiple concurrent branches, returning when **all** branches complete.

[select](https://docs.rs/laravel-rust/0.1.4/laravel/task/macro.select.html)  
Waits on multiple concurrent branches, returning when the **first** branch completes, cancelling the remaining branches.

[try_join](https://docs.rs/laravel-rust/0.1.4/laravel/task/macro.try_join.html)  
Waits on multiple concurrent branches, returning when **all** branches complete with `Ok(_)` or on the first `Err(_)`.

<a id="structs"></a>

## Structs

[Tick](struct.Tick.md)  
A callback that repeats at an interval in the application’s long-lived processes, added with [`Ticks::every`](struct.Ticks.md#method.every "method laravel::task::Ticks::every").

[Ticks](struct.Ticks.md)  
The ticks that the application runs in its long-lived processes.

[TimedOut](struct.TimedOut.md)  
The error for an operation that didn’t finish within the limit that [`timeout`](fn.timeout.md "fn laravel::task::timeout") gave it.

<a id="functions"></a>

## Functions

[background](fn.background.md)  
Starts best-effort async work and reports its errors and unwind panics.

[map](fn.map.md)  
Runs `operation` for each item in `items`, with at most `limit` operations in flight at once, and returns their results in the order of `items`.

[sleep](fn.sleep.md)  
Waits for `span`, such as `500.milliseconds()`, without blocking the thread.

[spawn](fn.spawn.md)  
Spawns an async task with the caller’s context and tracing span.

[spawn_blocking](fn.spawn_blocking.md)  
Runs a synchronous closure on Tokio’s blocking pool, with the caller’s context and tracing span.

[timeout](fn.timeout.md)  
Runs `future` with a time limit, such as `3.seconds()`, and returns its output.
