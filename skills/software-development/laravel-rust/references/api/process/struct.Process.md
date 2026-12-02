> Laravel Rust 0.1.4 · `laravel::process::Process` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.Process.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#88)

[laravel](../index.md)::[process](index.md)

# Struct Process 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#88)

``` rust
pub struct Process { /* private fields */ }
```

A command to run, with its options.

Build a process with [`Process::new`](#method.new "associated function laravel::process::Process::new") or [`Process::shell`](#method.shell "associated function laravel::process::Process::shell"). Then [`run`](#method.run "method laravel::process::Process::run") it to wait for its result, or [`start`](#method.start "method laravel::process::Process::start") it to keep working while it runs.

``` rust
use laravel::process::Process;
use laravel::time::ToSpan;

let result = Process::new(["bash", "import.sh"])
    .path("scripts")
    .timeout(2.minutes())
    .input("first,second\n")
    .run()
    .await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Process"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#96)

### `impl Process`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#104)

#### `pub fn new<I>(command: I) -> Process`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<I as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\>,

A command as a program and its arguments, run without a shell.

``` rust
use laravel::process::Process;

let process = Process::new(["git", "log", "--oneline"]);
```

<a id="method.shell"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#141)

#### `pub fn shell(script: impl Into<String>) -> Process`

A command line run by the system’s shell: `sh -c` on Unix, `cmd /C` on Windows.

Use a shell command for pipes, redirects, and globs. Never interpolate untrusted input into the script. Pass untrusted input to [`Process::new`](#method.new "associated function laravel::process::Process::new") as an argument instead.

``` rust
use laravel::process::Process;

let process = Process::shell("cat example.txt | grep -i laravel");
```

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#155)

#### `pub fn path(self, path: impl Into<PathBuf>) -> Process`

Set the process’s working directory.

A relative path resolves against the application’s base path. The default working directory is the base path.

<a id="method.timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#172)

#### `pub fn timeout(self, timeout: impl Into<ZonedDateTimeArithmetic>) -> Process`

Kill the process and fail with [`ProcessTimedOut`](struct.ProcessTimedOut.md "struct laravel::process::ProcessTimedOut") once it has run this long.

`timeout` is a span such as `5.minutes()` or a `std::time::Duration`. The default timeout is 60 seconds. A zero or negative timeout removes the timeout, as [`forever`](#method.forever "method laravel::process::Process::forever") does.

``` rust
use laravel::process::Process;
use laravel::time::ToSpan;

let process = Process::new(["bash", "import.sh"]).timeout(5.minutes());
```

<a id="method.forever"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#180)

#### `pub fn forever(self) -> Process`

Remove the timeout, so the process runs until it exits.

An [`idle_timeout`](#method.idle_timeout "method laravel::process::Process::idle_timeout") still applies.

<a id="method.idle_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#190)

#### `pub fn idle_timeout( self, timeout: impl Into<ZonedDateTimeArithmetic>, ) -> Process`

Kill the process and fail with [`ProcessTimedOut`](struct.ProcessTimedOut.md "struct laravel::process::ProcessTimedOut") once it has gone this long without writing any output.

`timeout` is a span such as `30.seconds()` or a `std::time::Duration`. A process has no idle timeout by default, and a zero or negative value removes it.

<a id="method.env"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#200)

#### `pub fn env( self, name: impl Into<OsString>, value: impl Into<OsString>, ) -> Process`

Set an environment variable for the process, overwriting any inherited or previously set value with the same name.

The process also inherits the application’s environment unless you call [`without_inheriting_env`](#method.without_inheriting_env "method laravel::process::Process::without_inheriting_env").

<a id="method.envs"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#209)

#### `pub fn envs<I, K, V>(self, variables: I) -> Process`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = [(K, V)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\>, K: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\>, V: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\>,

Set several environment variables for the process.

Each variable overwrites any inherited or previously set value with the same name, as with [`env`](#method.env "method laravel::process::Process::env").

<a id="method.remove_env"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#224)

#### `pub fn remove_env(self, name: impl Into<OsString>) -> Process`

Remove an inherited environment variable from the process.

<a id="method.without_inheriting_env"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#241)

#### `pub fn without_inheriting_env(self) -> Process`

Start the process without the application’s environment.

The process sees only the variables set with [`env`](#method.env "method laravel::process::Process::env") and [`envs`](#method.envs "method laravel::process::Process::envs"), wherever this call appears in the chain. Set `PATH` yourself if the program needs it.

``` rust
use laravel::process::Process;

let process = Process::new(["node", "render.js"])
    .without_inheriting_env()
    .env("NODE_ENV", "production");
```

<a id="method.input"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#249)

#### `pub fn input(self, input: impl Into<Vec<u8>>) -> Process`

Write to the process’s standard input, then close it.

Without input, the process reads an empty standard input.

<a id="method.quietly"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#260)

#### `pub fn quietly(self) -> Process`

Leave the output out of the process’s result, so a process that writes a lot of output doesn’t keep all of it in memory.

[`ProcessResult::output`](struct.ProcessResult.md#method.output "method laravel::process::ProcessResult::output") and [`ProcessResult::error_output`](struct.ProcessResult.md#method.error_output "method laravel::process::ProcessResult::error_output") return empty strings. The [`on_output`](#method.on_output "method laravel::process::Process::on_output") callback and [`RunningProcess::chunks`](struct.RunningProcess.md#method.chunks "method laravel::process::RunningProcess::chunks") still receive every chunk.

<a id="method.on_output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#287)

#### `pub fn on_output( self, callback: impl FnMut(&Output) + Send + 'static, ) -> Process`

Call a function with each chunk of output as soon as it’s read.

Chunks from standard output and standard error arrive in the order Laravel reads them, with the bytes exactly as the process wrote them. A chunk may hold part of a line or several lines. The callback runs on the task that reads the output, so a slow callback delays reading. To do async work with each chunk, [start](#method.start "method laravel::process::Process::start") the process and read its [`chunks`](struct.RunningProcess.md#method.chunks "method laravel::process::RunningProcess::chunks").

``` rust
use laravel::process::{OutputKind, Process};

Process::new(["npm", "run", "build"])
    .on_output(|output| match output.kind() {
        OutputKind::Stdout => print!("{}", output.text()),
        OutputKind::Stderr => eprint!("{}", output.text()),
    })
    .run()
    .await?;
```

<a id="method.run"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#309)

#### `pub fn run(self) -> impl Future<Output = Result<ProcessResult, Error>> + Send`

Run the process and wait for its result.

A nonzero exit status is part of the result, not an error. Chain [`ensure_successful`](struct.ProcessResult.md#method.ensure_successful "method laravel::process::ProcessResult::ensure_successful") to turn a nonzero exit status into an error. Dropping the future, such as when a request is cancelled, kills the process.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error if the process can’t start, times out, or its output can’t be read. While processes are [faked](fn.fake.md "fn laravel::process::fake"), it also returns an error for a stray process or for a sequence that has run out.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if called outside a request, a command, or `Application::scope`.

<a id="method.start"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#353)

#### `pub fn start(self) -> Result<RunningProcess, Error>`

Start the process and return a [`RunningProcess`](struct.RunningProcess.md "struct laravel::process::RunningProcess") while it runs.

A background task reads the process’s output, so the process never blocks on a full pipe. Dropping the [`RunningProcess`](struct.RunningProcess.md "struct laravel::process::RunningProcess") kills the process.

``` rust
use laravel::process::Process;

let mut server = Process::new(["node", "bootstrap/ssr/app.js"]).forever().start()?;
if server.wait_until(|output| output.text().contains("Listening")).await {
    // ...
}
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error if the process can’t start. While processes are [faked](fn.fake.md "fn laravel::process::fake"), it also returns an error for a stray process or for a sequence that has run out.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics if called outside a request, a command, or `Application::scope`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Process"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#392)

### `impl Debug for Process`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#393)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
