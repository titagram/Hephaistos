> Laravel Rust 0.1.4 · `laravel::process::ProcessFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.ProcessFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#88)

[laravel](../index.md)::[process](index.md)

# Struct ProcessFake 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#88)

``` rust
pub struct ProcessFake { /* private fields */ }
```

An active process fake, with assertions about the processes that ran.

The handle isn’t `Clone`, because its lifetime decides when the fake is active.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ProcessFake"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#92)

### `impl ProcessFake`

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#115)

#### `pub fn with(self, pattern: &str, fake: impl Into<FakeHandler>) -> ProcessFake`

Fake commands matching a pattern, where `*` matches anything.

Patterns match the [command line](struct.Invocation.md#method.command "method laravel::process::Invocation::command"), such as `git status` for `["git", "status"]`, and the first matching pattern wins. A fake is a string of output, a [`result`](fn.result.md "fn laravel::process::result"), a [`sequence`](fn.sequence.md "fn laravel::process::sequence"), or a closure that receives the [`Invocation`](struct.Invocation.md "struct laravel::process::Invocation") and returns a result.

Faked output reaches [`on_output`](struct.Process.md#method.on_output "method laravel::process::Process::on_output") and [`chunks`](struct.RunningProcess.md#method.chunks "method laravel::process::RunningProcess::chunks") one line per chunk, with standard output first, so tests see the same chunks on every run.

``` rust
use laravel::process::{self, Invocation};
let processes = process::fake()
    .with("git rev-parse *", "a1b2c3\n")
    .with("bash import.sh", process::result().exit_code(1))
    .with("ls *", process::sequence(["first\n", "second\n"]))
    .with("cat *", |process: &Invocation| process::result().output(process.command()));
```

<a id="method.prevent_stray_processes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#126)

#### `pub fn prevent_stray_processes(self) -> ProcessFake`

Fail any process that no pattern matches, instead of giving it an empty result.

<a id="method.ran"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#133)

#### `pub fn ran(&self) -> Vec<Invocation>`

The processes that ran, in order.

<a id="method.assert_ran"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#143)

#### `pub fn assert_ran(&self, command: &str) -> &ProcessFake`

Assert that a process with this exact command line ran.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if no such process ran. The message lists the commands that did run.

<a id="method.assert_ran_where"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#172)

#### `pub fn assert_ran_where( &self, predicate: impl Fn(&Invocation) -> bool, ) -> &ProcessFake`

Assert that a process satisfying the predicate ran.

``` rust
processes.assert_ran_where(|process| {
    process.command() == "bash import.sh" && process.path().ends_with("scripts")
});
```

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics if no process satisfies the predicate, or if the predicate panics.

<a id="method.assert_ran_times"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#189)

#### `pub fn assert_ran_times(&self, command: &str, times: usize) -> &ProcessFake`

Assert how many times a process with this exact command line ran, including zero.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics if the process ran a different number of times.

<a id="method.assert_ran_in_order"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#205)

#### `pub fn assert_ran_in_order<I>(&self, expected: I) -> &ProcessFake`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html), \<I as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

Assert that exactly these command lines ran, in this order.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics if other commands ran, or if the commands ran in another order.

<a id="method.assert_not_ran"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#226)

#### `pub fn assert_not_ran(&self, command: &str) -> &ProcessFake`

Assert that no process with this exact command line ran.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics if such a process ran.

<a id="method.assert_nothing_ran"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#236)

#### `pub fn assert_nothing_ran(&self) -> &ProcessFake`

Assert that no process ran.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics if any process ran. The message lists the commands that ran.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ProcessFake"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#248)

### `impl Debug for ProcessFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#249)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
