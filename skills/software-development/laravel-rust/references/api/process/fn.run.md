> Laravel Rust 0.1.4 · `laravel::process::run` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/fn.run.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#60)

[laravel](../index.md)::[process](index.md)

# Function run 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#60)

``` rust
pub fn run<I>(
    command: I,
) -> impl Future<Output = Result<ProcessResult, Error>> + Sendwhere
    I: IntoIterator,
    <I as IntoIterator>::Item: Into<OsString>,
```

Run a command with the default options and wait for its result.

This is the same as [`Process::new(command).run()`](struct.Process.md#method.run "method laravel::process::Process::run"). A nonzero exit status is part of the result, not an error. Chain [`ensure_successful`](struct.ProcessResult.md#method.ensure_successful "method laravel::process::ProcessResult::ensure_successful") to turn a nonzero exit status into an error.

<a id="errors"></a>

## [§](#errors)Errors

Returns an error if the process can’t start, times out, or its output can’t be read. While processes are [faked](fn.fake.md "fn laravel::process::fake"), it also returns an error for a stray process or for a sequence that has run out.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside a request, a command, or `Application::scope`.

``` rust
let result = laravel::process::run(["ls", "-la"]).await?;
println!("{}", result.output());
```
