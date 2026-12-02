> Laravel Rust 0.1.4 · `laravel::task::Ticks` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/struct.Ticks.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#54)

[laravel](../index.md)::[task](index.md)

# Struct Ticks 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#54)

``` rust
pub struct Ticks { /* private fields */ }
```

The ticks that the application runs in its long-lived processes.

A tick is a callback that repeats at an interval in each process, such as flushing counters buffered in memory or refreshing feature flags. Define ticks with [`ApplicationBuilder::with_ticks`](../foundation/struct.ApplicationBuilder.md#method.with_ticks) or [`Registrar::ticks`](../container/struct.Registrar.md#method.ticks). The server, each `queue:work` worker, and each command with the `with_ticks` option of [`command`](../console/attr.command.md) run them. A tick’s [`when`](struct.Tick.md#method.when "method laravel::task::Tick::when") condition limits it to some of those processes. Other console commands and tests don’t run ticks, but a test may run one tick with `Application::tick`.

Each tick runs in a context of its own, where `resolve`, `config`, and `once` work as they do in a request. Its log lines carry a `tick` span with the tick’s name, whatever the log level. Creating the application fails with `StartupError::Ticks` when a tick has a zero interval, a jitter as long as its interval, an empty name, or an unregistered service, and when two ticks share a name.

When the process stops, it stops starting ticks and waits for the requests or jobs, background work, and ticks in progress. Then it runs the [`run_on_shutdown`](struct.Tick.md#method.run_on_shutdown "method laravel::task::Tick::run_on_shutdown") ticks. At the shutdown deadline, the process cuts off any tick that is still running.

``` rust
use laravel::container::Inject;
use laravel::time::ToSpan;

async fn flush_view_counts(counts: Inject<ViewCounts>) -> laravel::Result<()> {
    counts.flush().await
}

laravel::Application::configure().with_ticks(|ticks, _| {
    ticks.every(10.seconds(), flush_view_counts).name("flush-view-counts").run_on_shutdown();
});
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Ticks"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#74)

### `impl Ticks`

<a id="method.every"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#86)

#### `pub fn every<H, Args>( &mut self, interval: impl Into<ZonedDateTimeArithmetic>, callback: H, ) -> &mut Tick`

where H: [Callback](../container/trait.Callback.md)\<Args\>, \<H as [Callback](../container/trait.Callback.md)\<Args\>\>::[Output](../container/trait.Callback.md#associatedtype.Output): [CallbackResult](../container/trait.CallbackResult.md),

Runs a callback every `interval`, such as `10.seconds()` with [`ToSpan`](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.ToSpan.html "trait laravel::prelude::ToSpan") in scope.

The interval counts from when the previous tick finishes, so ticks never overlap. The callback is an async function or closure that returns `()` or `laravel::Result<()>`. It may take `Inject<T>` services and `Section<T>` config sections, which the container resolves on each tick. The error handler reports the callback’s errors and panics, and the next tick runs as usual.

Returns the [`Tick`](struct.Tick.md "struct laravel::task::Tick"), so you can name and configure it.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Ticks"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#271)

### `impl Debug for Ticks`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#272)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Ticks"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#53)

### `impl Default for Ticks`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#53)

#### `fn default() -> Ticks`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
