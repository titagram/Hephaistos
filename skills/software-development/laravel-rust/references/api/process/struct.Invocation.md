> Laravel Rust 0.1.4 · `laravel::process::Invocation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.Invocation.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#412)

[laravel](../index.md)::[process](index.md)

# Struct Invocation 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#412)

``` rust
pub struct Invocation { /* private fields */ }
```

A process as it ran, with its command and options, for fakes and their assertions.

``` rust
use laravel::process::Invocation;
use laravel::time::ToSpan;

fn is_import(process: &Invocation) -> bool {
    process.command() == "bash import.sh" && process.timeout() == Some(1.minutes().into())
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Invocation"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#438)

### `impl Invocation`

<a id="method.command"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#443)

#### `pub fn command(&self) -> &str`

The command line, with the arguments quoted for a shell, such as `ls -la 'my files'`.

For a [shell](struct.Process.md#method.shell "associated function laravel::process::Process::shell") command, this is the script as written. Fake patterns and assertions match against this string.

<a id="method.program"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#451)

#### `pub fn program(&self) -> &OsStr`

The program, such as `git`.

For a [shell](struct.Process.md#method.shell "associated function laravel::process::Process::shell") command, the program is the shell, which is `sh` on Unix and `cmd` on Windows.

<a id="method.arguments"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#466)

#### `pub fn arguments(&self) -> &[OsString]`

The arguments after the program, exactly as given and without quoting.

For a [shell](struct.Process.md#method.shell "associated function laravel::process::Process::shell") command, the arguments are the shell’s flag and the script.

``` rust
use laravel::process::Invocation;

fn converts_my_photo(process: &Invocation) -> bool {
    process.program() == "convert" && process.arguments() == ["my photo.png", "out.png"]
}
```

<a id="method.path"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#471)

#### `pub fn path(&self) -> &Path`

The working directory, resolved against the application’s base path.

<a id="method.timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#476)

#### `pub fn timeout(&self) -> Option<ExactDuration>`

The timeout, or `None` for a process that runs [forever](struct.Process.md#method.forever "method laravel::process::Process::forever").

<a id="method.idle_timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#481)

#### `pub fn idle_timeout(&self) -> Option<ExactDuration>`

The idle timeout, or `None` if the process has no idle timeout.

<a id="method.env"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#489)

#### `pub fn env(&self, name: impl AsRef<OsStr>) -> Option<&OsStr>`

The value set for an environment variable with [`Process::env`](struct.Process.md#method.env "method laravel::process::Process::env") or [`Process::envs`](struct.Process.md#method.envs "method laravel::process::Process::envs").

Returns `None` for an inherited variable and for a variable removed with [`Process::remove_env`](struct.Process.md#method.remove_env "method laravel::process::Process::remove_env").

<a id="method.inherits_env"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#494)

#### `pub fn inherits_env(&self) -> bool`

Whether the process inherits the application’s environment.

<a id="method.input"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#499)

#### `pub fn input(&self) -> Option<&[u8]>`

The standard input written to the process, if any.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Invocation"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#411)

### `impl Clone for Invocation`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#411)

#### `fn clone(&self) -> Invocation`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Invocation"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#425)

### `impl Debug for Invocation`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/mod.rs#426)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
