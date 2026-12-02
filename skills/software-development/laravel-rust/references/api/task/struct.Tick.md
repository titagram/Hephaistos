> Laravel Rust 0.1.4 · `laravel::task::Tick` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/task/struct.Tick.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#60)

[laravel](../index.md)::[task](index.md)

# Struct Tick 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#60)

``` rust
pub struct Tick { /* private fields */ }
```

A callback that repeats at an interval in the application’s long-lived processes, added with [`Ticks::every`](struct.Ticks.md#method.every "method laravel::task::Ticks::every").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Tick"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#126)

### `impl Tick`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#132)

#### `pub fn name(&mut self, name: impl Into<String>) -> &mut Tick`

Names the tick, for its log lines and for `Application::tick`.

Without a name, a function tick is named by the function’s path, and a closure tick by where it’s added. Two ticks with the same name stop the application from starting, so a package should start its ticks’ names with the package’s name, as in `flags:refresh`.

<a id="method.immediately"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#141)

#### `pub const fn immediately(&mut self) -> &mut Tick`

Runs the first tick as soon as the process starts, rather than one interval later.

The server takes requests, and a worker takes jobs, without waiting for the first tick to finish.

<a id="method.jitter"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#150)

#### `pub fn jitter( &mut self, jitter: impl Into<ZonedDateTimeArithmetic>, ) -> &mut Tick`

Varies each wait between ticks by a random amount up to `jitter`, longer or shorter than the interval, so processes started together don’t all tick at once.

The jitter must be shorter than the interval.

<a id="method.run_on_shutdown"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#160)

#### `pub const fn run_on_shutdown(&mut self) -> &mut Tick`

Runs the tick once more when the process stops, so the data that requests or jobs buffered isn’t lost.

This last tick runs after the requests or jobs in progress and their background work finish. The `server` section’s `shutdown_timeout` limits how long it may run.

<a id="method.when"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#185)

#### `pub fn when( &mut self, condition: impl Fn(&Host) -> bool + Send + Sync + 'static, ) -> &mut Tick`

Runs the tick only when `condition` returns `true` for the process’s [`Host`](../foundation/enum.Host.md "enum laravel::foundation::Host").

The condition runs before each tick, including the last one that [`run_on_shutdown`](#method.run_on_shutdown "method laravel::task::Tick::run_on_shutdown") adds, in the tick’s context, so `config()` works inside it. When it returns `false`, the tick waits one more interval. Calling `when` again replaces the condition. `Application::tick` runs the tick without checking it.

``` rust
use laravel::foundation::Host;
use laravel::time::ToSpan;

laravel::Application::configure().with_ticks(|ticks, _| {
    ticks.every(10.seconds(), || async {}).name("flush-view-counts").when(|host| host.is_server());
    ticks
        .every(10.seconds(), || async {})
        .name("flush-priority-metrics")
        .when(|host| matches!(host, Host::Worker { queues, .. } if queues.iter().any(|queue| queue == "high")));
});
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Tick"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#277)

### `impl Debug for Tick`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/task/ticks.rs#278)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
