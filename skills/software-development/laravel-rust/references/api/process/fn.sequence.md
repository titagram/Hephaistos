> Laravel Rust 0.1.4 · `laravel::process::sequence` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/fn.sequence.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#76)

[laravel](../index.md)::[process](index.md)

# Function sequence 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#76)

``` rust
pub fn sequence<I>(results: I) -> FakeSequencewhere
    I: IntoIterator,
    <I as IntoIterator>::Item: Into<FakeResult>,
```

Build results for successive runs of a faked command, for [`ProcessFake::with`](struct.ProcessFake.md#method.with "method laravel::process::ProcessFake::with").

Running the command again after the last result returns an error.

``` rust
use laravel::process;

let results = process::sequence(["first\n", "second\n"]);
```
