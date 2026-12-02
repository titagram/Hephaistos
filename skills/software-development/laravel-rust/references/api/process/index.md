> Laravel Rust 0.1.4 · `laravel::process` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/process.rs#1)

[laravel](../index.md)

# Module process 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/process.rs#1)

Run other programs, such as `git`, `ffmpeg`, or a build script, and read what they wrote.

[`run`](fn.run.md "fn laravel::process::run") runs a command and waits for its [`ProcessResult`](struct.ProcessResult.md "struct laravel::process::ProcessResult"). [`Process`](struct.Process.md "struct laravel::process::Process") sets options first, and [`Process::start`](struct.Process.md#method.start "method laravel::process::Process::start") returns a [`RunningProcess`](struct.RunningProcess.md "struct laravel::process::RunningProcess") you can read from, signal, or stop while it runs. [`fake`](fn.fake.md "fn laravel::process::fake") replaces processes in tests. The [processes guide](../../manual/processes.md) walks through each of these.

A command is a list of arguments that Laravel passes to the program without a shell, so input can’t change what runs. When you need pipes or globs, [`Process::shell`](struct.Process.md#method.shell "associated function laravel::process::Process::shell") runs the command through a shell instead. Processes start in the application’s base path, inherit its environment, and time out after 60 seconds.

``` rust
use laravel::process::{self, Process};
use laravel::time::ToSpan;

let status = process::run(["git", "status", "--porcelain"]).await?;
if status.output().is_empty() {
    // ...
}

Process::new(["bash", "import.sh"])
    .timeout(2.minutes())
    .env("IMPORT_PATH", "storage/imports")
    .run()
    .await?
    .ensure_successful()?;
```

A run returns once the process exits. It doesn’t wait for programs the process started in the background, such as a server launched with `&`, and its result leaves out what they write afterward. If you pass a whole command line as one argument, such as `Process::new(["node report.js"])`, the process fails to start, and the error says to split the arguments. Without an inherited `PATH`, Unix looks for the program in a short default list of directories. A zero or negative timeout means no timeout.

On Unix, each process leads its own process group. Signals, [`RunningProcess::stop`](struct.RunningProcess.md#method.stop "method laravel::process::RunningProcess::stop"), timeouts, and dropping the process reach the whole group, so they also stop the programs it started. Pressing Ctrl+C signals the application but not the process, which stops when the application drops it. When a process exits on its own, programs it started in the background keep running, as does a program that moves to its own process group.

Output without a line ending, such as a prompt or a progress bar redrawn with `\r`, reaches [`Process::on_output`](struct.Process.md#method.on_output "method laravel::process::Process::on_output") and [`RunningProcess::chunks`](struct.RunningProcess.md#method.chunks "method laravel::process::RunningProcess::chunks") right away. A chunk can end mid-word, so [`RunningProcess::wait_until`](struct.RunningProcess.md#method.wait_until "method laravel::process::RunningProcess::wait_until") can miss text split across two chunks. A started fake has already finished when `start` returns.

<a id="structs"></a>

## Structs

[Chunks](struct.Chunks.md)  
A [`Stream`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html "trait laravel::stream::Stream") of a running process’s [`Output`](struct.Output.md "struct laravel::process::Output"), one chunk at a time.

[FakeHandler](struct.FakeHandler.md)  
A fake for [`ProcessFake::with`](struct.ProcessFake.md#method.with "method laravel::process::ProcessFake::with"), made from a string of output, a [`result`](fn.result.md "fn laravel::process::result"), a [`sequence`](fn.sequence.md "fn laravel::process::sequence"), or a closure that returns a result.

[FakeResult](struct.FakeResult.md)  
A faked process’s output and exit code, or the way it fails.

[FakeSequence](struct.FakeSequence.md)  
Successive results for a faked command, from [`sequence`](fn.sequence.md "fn laravel::process::sequence").

[Invocation](struct.Invocation.md)  
A process as it ran, with its command and options, for fakes and their assertions.

[Output](struct.Output.md)  
A chunk of output, as the process wrote it.

[Process](struct.Process.md)  
A command to run, with its options.

[ProcessFailed](struct.ProcessFailed.md)  
The error from [`ProcessResult::ensure_successful`](struct.ProcessResult.md#method.ensure_successful "method laravel::process::ProcessResult::ensure_successful") when a process exited with a nonzero code or was killed by a signal.

[ProcessFake](struct.ProcessFake.md)  
An active process fake, with assertions about the processes that ran.

[ProcessResult](struct.ProcessResult.md)  
What a finished process wrote, and how it exited.

[ProcessTimedOut](struct.ProcessTimedOut.md)  
The error when Laravel kills a process that ran past its [timeout](struct.Process.md#method.timeout "method laravel::process::Process::timeout") or [idle timeout](struct.Process.md#method.idle_timeout "method laravel::process::Process::idle_timeout").

[RunningProcess](struct.RunningProcess.md)  
A process [started](struct.Process.md#method.start "method laravel::process::Process::start") in the background.

<a id="enums"></a>

## Enums

[OutputKind](enum.OutputKind.md)  
Standard output or standard error.

<a id="functions"></a>

## Functions

[fake](fn.fake.md)  
Fake this application’s processes, so that no process runs and the fake records each one.

[result](fn.result.md)  
Build a faked process’s result for [`ProcessFake::with`](struct.ProcessFake.md#method.with "method laravel::process::ProcessFake::with").

[run](fn.run.md)  
Run a command with the default options and wait for its result.

[sequence](fn.sequence.md)  
Build results for successive runs of a faked command, for [`ProcessFake::with`](struct.ProcessFake.md#method.with "method laravel::process::ProcessFake::with").
