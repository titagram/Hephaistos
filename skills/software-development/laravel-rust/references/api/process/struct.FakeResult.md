> Laravel Rust 0.1.4 · `laravel::process::FakeResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.FakeResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#258)

[laravel](../index.md)::[process](index.md)

# Struct FakeResult 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#258)

``` rust
pub struct FakeResult { /* private fields */ }
```

A faked process’s output and exit code, or the way it fails.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#271)

### `impl FakeResult`

<a id="method.output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#274)

#### `pub fn output(self, output: impl Into<Vec<u8>>) -> FakeResult`

Set what the process writes to standard output.

<a id="method.error_output"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#281)

#### `pub fn error_output(self, output: impl Into<Vec<u8>>) -> FakeResult`

Set what the process writes to standard error.

<a id="method.exit_code"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#288)

#### `pub fn exit_code(self, code: i32) -> FakeResult`

Set the exit code, which defaults to `0`.

<a id="method.timed_out"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#304)

#### `pub fn timed_out(self) -> FakeResult`

Time out, as a process that ran too long would.

Running the process returns a [`ProcessTimedOut`](struct.ProcessTimedOut.md "struct laravel::process::ProcessTimedOut") error, whose result holds this fake’s output.

``` rust
use laravel::process;

let slow = process::result().output("Importing...\n").timed_out();
```

<a id="method.failed_to_start"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#320)

#### `pub fn failed_to_start(self, kind: ErrorKind) -> FakeResult`

Fail to start, as a process whose program is missing or can’t run would.

Running the process returns an [`io::Error`](https://doc.rust-lang.org/nightly/core/io/error/struct.Error.html "struct core::io::error::Error") of this kind, as it would for a real process.

``` rust
use laravel::process;
use std::io;

let missing = process::result().failed_to_start(io::ErrorKind::NotFound);
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

### `impl Clone for FakeResult`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

#### `fn clone(&self) -> FakeResult`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

### `impl Debug for FakeResult`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

### `impl Default for FakeResult`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

#### `fn default() -> FakeResult`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

### `impl Eq for FakeResult`

<a id="impl-From%3C%26str%3E-for-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#338)

### `impl From<&str> for FakeResult`

Standard output, for a successful process.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#339)

#### `fn from(output: &str) -> FakeResult`

Converts to this type from the input type.

<a id="impl-From%3CFakeResult%3E-for-FakeHandler"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#366)

### `impl From<FakeResult> for FakeHandler`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#367)

#### `fn from(result: FakeResult) -> FakeHandler`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#345)

### `impl From<String> for FakeResult`

Standard output, for a successful process.

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#346)

#### `fn from(output: String) -> FakeResult`

Converts to this type from the input type.

<a id="impl-PartialEq-for-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

### `impl PartialEq for FakeResult`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

#### `fn eq(&self, other: &FakeResult) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-FakeResult"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#257)

### `impl StructuralPartialEq for FakeResult`
