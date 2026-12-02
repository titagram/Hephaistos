> Laravel Rust 0.1.4 · `laravel::process::result` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/fn.result.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#63)

[laravel](../index.md)::[process](index.md)

# Function result 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#63)

``` rust
pub fn result() -> FakeResult
```

Build a faked process’s result for [`ProcessFake::with`](struct.ProcessFake.md#method.with "method laravel::process::ProcessFake::with").

The result succeeds with no output unless you change it. A nonzero exit code makes the run’s result [failed](struct.ProcessResult.md#method.failed "method laravel::process::ProcessResult::failed"), as it would for a real process.

``` rust
use laravel::process;

let failed = process::result()
    .output("Importing users...\n")
    .error_output("No such file\n")
    .exit_code(1);
```
