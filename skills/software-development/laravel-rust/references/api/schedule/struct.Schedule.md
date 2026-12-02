> Laravel Rust 0.1.4 · `laravel::schedule::Schedule` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/struct.Schedule.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#61)

[laravel](../index.md)::[schedule](index.md)

# Struct Schedule 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#61)

``` rust
pub struct Schedule { /* private fields */ }
```

The tasks that service providers and the application register, in the order they register them.

Each call adds a new task, so you may schedule the same command twice with different options. A new task runs every minute, concurrently with other tasks, until you set its frequency or mark it [`blocking`](struct.Task.md#method.blocking "method laravel::schedule::Task::blocking"). The scheduler reads all times in UTC.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Schedule"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#146)

### `impl Schedule`

<a id="method.use_cache"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#159)

#### `pub fn use_cache(&mut self, store: impl Into<String>) -> &mut Schedule`

Choose the cache store that holds the overlap locks of [`Task::without_overlapping`](struct.Task.md#method.without_overlapping "method laravel::schedule::Task::without_overlapping"), the claims of [`Task::on_one_runner`](struct.Task.md#method.on_one_runner "method laravel::schedule::Task::on_one_runner"), and the signal of `schedule:interrupt`.

The scheduler uses the application’s default cache store unless you choose another. Every server that runs the scheduler must use the same shared store and cache prefix.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.use_cache("database");
    schedule.call(|| async {}).name("heartbeat").on_one_runner();
});
```

<a id="method.call"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#179)

#### `pub fn call<H, Args>(&mut self, callback: H) -> &mut Task`

where H: [Callback](../container/trait.Callback.md)\<Args\>, \<H as [Callback](../container/trait.Callback.md)\<Args\>\>::[Output](../container/trait.Callback.md#associatedtype.Output): [CallbackResult](../container/trait.CallbackResult.md),

Schedule an async callback.

The callback may take `Inject<T>` services and `Section<T>` config sections, and it returns `()` or `laravel::Result<()>`. It runs in the scheduler’s own process, so it can’t write to a task’s output file.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async { tracing::info!("heartbeat"); }).every_five_minutes();
});
```

`schedule:list` shows a function by its path and a closure by the place that schedules it, such as `Closure at: src/console/mod.rs:12`.

<a id="method.job"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#211)

#### `pub fn job<J>(&mut self, job: J) -> &mut Task`

where J: [Job](../queue/trait.Job.md),

Schedule a queued [job](../queue/trait.Job.md "trait laravel::queue::Job") to be dispatched on a recurring basis.

Each run dispatches a fresh copy of the job onto the queue. Chain [`on_queue`](struct.Task.md#method.on_queue "method laravel::schedule::Task::on_queue") or [`on_connection`](struct.Task.md#method.on_connection "method laravel::schedule::Task::on_connection") to override where the job is dispatched.

``` rust
use laravel::schedule::Weekday;

laravel::Application::configure().with_schedule(|schedule, _| {
    schedule
        .job(SendWeeklyDigest)
        .on_queue("emails")
        .weekly_on(Weekday::Monday, "08:00");
});
```

<a id="method.command"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#246)

#### `pub fn command(&mut self, command: impl Into<String>) -> &mut Task`

Schedule one of the application’s registered commands.

`schedule:run` starts a new process of the application’s binary in the base path and runs the command there with `--no-interaction`. Tests run the command in the test’s own process instead.

Laravel splits the command line into words as a POSIX shell would, without environment expansion or command substitution. The first word names the command, and the rest are its arguments, which come before any [`Task::args`](struct.Task.md#method.args "method laravel::schedule::Task::args"). A word that starts with `#` starts a comment, so quote it, as in `"slack:post '#deploys'"`. The task’s description is the command line as written, with surrounding whitespace trimmed.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.command("emails:send Taylor --force").daily();
});
```

The application doesn’t start if the command line is empty, has an unmatched quote or escape, names an unregistered command, or names one of the scheduler’s own `schedule:*` commands.

<a id="method.exec"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#273)

#### `pub fn exec(&mut self, program: impl Into<OsString>) -> &mut Task`

Schedule another program, run without a shell, with arguments from [`Task::args`](struct.Task.md#method.args "method laravel::schedule::Task::args").

The program runs in the base path with empty standard input. The scheduler discards its output unless you send the output to a file with [`Task::send_output_to`](struct.Task.md#method.send_output_to "method laravel::schedule::Task::send_output_to").

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.exec("node").args(["scripts/report.js"]).hourly();
});
```

<a id="method.shell"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#289)

#### `pub fn shell(&mut self, command: impl Into<String>) -> &mut Task`

Schedule a command line run by the system’s shell: `sh -c` on Unix, `cmd /C` on Windows.

Use a shell command for pipes, redirects, and globs, and never interpolate untrusted input into it. The command runs in the base path. The scheduler discards its output unless you send the output to a file with [`Task::send_output_to`](struct.Task.md#method.send_output_to "method laravel::schedule::Task::send_output_to").

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.shell("node scripts/report.js > storage/report.txt").daily();
});
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Schedule"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#299)

### `impl Debug for Schedule`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#300)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Schedule"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#60)

### `impl Default for Schedule`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#60)

#### `fn default() -> Schedule`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-ScheduleInternals-for-Schedule"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#117)

### `impl ScheduleInternals for Schedule`

<a id="method.discover"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#118)

#### `fn discover(&mut self, crate_name: &str, config: &Config)`

Add the tasks of a crate’s [`tasks`](attr.tasks.md "attr laravel::schedule::tasks") functions, once per crate.

<a id="method.check"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/mod.rs#133)

#### `fn check(&self, app: &App) -> Result<(), String>`

Validate all scheduled tasks and their injected dependencies against `app`. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/schedule/trait.ScheduleInternals.html#tymethod.check)
