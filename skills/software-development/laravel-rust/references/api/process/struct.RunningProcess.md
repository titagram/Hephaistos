> Laravel Rust 0.1.4 · `laravel::process::RunningProcess` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.RunningProcess.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#41)

[laravel](../index.md)::[process](index.md)

# Struct RunningProcess 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#41)

``` rust
pub struct RunningProcess { /* private fields */ }
```

A process [started](struct.Process.md#method.start "method laravel::process::Process::start") in the background.

A background task reads the output as the process runs, so the process never blocks on a full pipe. Call [`wait`](#method.wait "method laravel::process::RunningProcess::wait") to wait for the process to finish, or [`stop`](#method.stop "method laravel::process::RunningProcess::stop") to stop it gracefully. Dropping the handle kills the process and, on Unix, every program it started.

``` rust
use laravel::process::Process;
use laravel::stream::StreamExt;

let mut import = Process::new(["bash", "import.sh"]).forever().start()?;
let mut chunks = import.chunks();

while let Some(output) = chunks.next().await {
    print!("{}", output.text());
}

let result = import.wait().await?.ensure_successful()?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RunningProcess"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#64)

### `impl RunningProcess`

<a id="method.command"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#94)

#### `pub fn command(&self) -> &str`

The command line that’s running.

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#99)

#### `pub fn id(&self) -> Option<u32>`

The operating system’s ID for the process, or `None` for a faked process.

<a id="method.running"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#104)

#### `pub fn running(&self) -> bool`

Whether the process is still running or Laravel is still reading its output.

<a id="method.chunks"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#125)

#### `pub fn chunks(&mut self) -> Chunks`

Take a stream of the process’s output, one chunk at a time as Laravel reads it.

The stream holds every chunk since the process started, exactly as the process wrote it, except chunks that [`wait_until`](#method.wait_until "method laravel::process::RunningProcess::wait_until") already read. A chunk may hold part of a line or several lines. The stream ends when the process closes its output.

Chunks stay queued in memory until you read them. If you won’t read a long-running process’s output, start the process [quietly](struct.Process.md#method.quietly "method laravel::process::Process::quietly") and drop its chunks with `drop(process.chunks())`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if an earlier call already took the chunks.

<a id="method.wait_until"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#154)

#### `pub async fn wait_until( &mut self, predicate: impl FnMut(&Output) -> bool, ) -> bool`

Wait until a chunk of output satisfies the predicate, such as a server saying it’s ready.

Returns `true` once a chunk matches, or `false` if the output ends first. The predicate sees each chunk as Laravel read it, and a chunk may hold part of a line or several lines, so text split across two chunks doesn’t match. [`chunks`](#method.chunks "method laravel::process::RunningProcess::chunks") doesn’t return the chunks that this method read.

``` rust
let mut server = laravel::process::Process::new(["node", "server.js"]).forever().start()?;

if !server.wait_until(|output| output.text().contains("Listening")).await {
    server.wait().await?.ensure_successful()?;
}
```

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics if [`chunks`](#method.chunks "method laravel::process::RunningProcess::chunks") already took the output.

<a id="method.signal"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#189)

#### `pub fn signal(&self, signal: Signal) -> Result<(), Error>`

Send a signal to the process, such as [`Signal::Terminate`](../console/enum.Signal.md#variant.Terminate "variant laravel::console::Signal::Terminate") or [`Signal::User2`](../console/enum.Signal.md#variant.User2 "variant laravel::console::Signal::User2").

The process runs in its own process group, so the signal also reaches the programs it started. A faked process ignores signals.

``` rust
use laravel::console::Signal;

let process = laravel::process::Process::new(["bash", "import.sh"]).start()?;
process.signal(Signal::Terminate)?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error if [`Signal::Unix`](../console/enum.Signal.md#variant.Unix "variant laravel::console::Signal::Unix") holds a number that isn’t a signal, or if the process has already finished.

<a id="method.stop"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#242)

#### `pub fn stop( self, grace: impl Into<ZonedDateTimeArithmetic>, ) -> impl Future<Output = Result<ProcessResult, Error>> + Send`

Stop the process gracefully, and return its result.

On Unix, `stop` sends [`Signal::Terminate`](../console/enum.Signal.md#variant.Terminate "variant laravel::console::Signal::Terminate") to the process and the programs it started. If the process is still running after the grace period, such as `10.seconds()` or a `std::time::Duration`, `stop` kills them. On Windows, `stop` kills the process immediately. If the process finishes on its own first, `stop` returns its result as usual. Dropping the future kills the process.

``` rust
use laravel::process::Process;
use laravel::time::ToSpan;

let server = Process::new(["node", "bootstrap/ssr/app.js"]).forever().start()?;
// ...
let result = server.stop(10.seconds()).await?;
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error if the process timed out before it was stopped, or if its output can’t be read.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Resumes a panic from the [`on_output`](struct.Process.md#method.on_output "method laravel::process::Process::on_output") callback.

<a id="method.wait"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#277)

#### `pub fn wait(self) -> impl Future<Output = Result<ProcessResult, Error>> + Send`

Wait for the process to finish and return its result.

Dropping the future, such as when a request is cancelled, kills the process.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error if the process times out or its output can’t be read.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Resumes a panic from the [`on_output`](struct.Process.md#method.on_output "method laravel::process::Process::on_output") callback.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-RunningProcess"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#307)

### `impl Debug for RunningProcess`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#308)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
