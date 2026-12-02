> Laravel Rust 0.1.4 · `laravel::config::logging::Logging` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/logging/struct.Logging.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#82)

[laravel](../../index.md)::[config](../index.md)::[logging](index.md)

# Struct Logging 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#82)

``` rust
pub struct Logging {
    pub level: LogLevel,
    pub format: LogFormat,
    pub channels: Vec<LogChannel>,
    pub path: PathBuf,
    pub days: usize,
}
```

The default log level and format, and the channels that receive each line.

| Field               | Variable                                                                                       | Default        |
|---------------------|------------------------------------------------------------------------------------------------|----------------|
| `level`             | `RUST_LOG`, or `LOG_LEVEL` when `RUST_LOG` isn’t set                                           | `info`         |
| `format`            | `LOG_FORMAT`                                                                                   | `text`         |
| `channels`          | `LOG_CHANNEL`, such as `daily,stderr` or `stderr,laravel-cloud-socket`                         | `stderr`       |
| A channel’s `level` | `LOG_DAILY_LEVEL`, `LOG_STDERR_LEVEL`, `LOG_STDOUT_LEVEL`, or `LOG_LARAVEL_CLOUD_SOCKET_LEVEL` | `level`        |
| `path`              |                                                                                                | `storage/logs` |
| `days`              | `LOG_DAILY_DAYS`                                                                               | `14`           |

Every channel receives every line. A channel may set its own level and format:

``` rust
use laravel::config::logging::{LogChannel, LogFormat, Logging};

fn logging(logging: &mut Logging) {
    logging.channels = vec![
        LogChannel::stderr(),
        LogChannel::daily().level("warn").format(LogFormat::Json),
    ];
}
```

<a id="fields"></a>

## Fields

<a id="structfield.level"></a>

[§](#structfield.level)`level: `[<code>LogLevel</code>](struct.LogLevel.md)

What’s logged, unless a channel sets its own level. The value is a level such as `debug`, or a filter such as `info,my_app=debug` in [`tracing`’s syntax](https://docs.rs/tracing-subscriber/0.3.23/x86_64-unknown-linux-gnu/tracing_subscriber/filter/env/struct.EnvFilter.html "struct tracing_subscriber::filter::env::EnvFilter").

<a id="structfield.format"></a>

[§](#structfield.format)`format: `[<code>LogFormat</code>](enum.LogFormat.md)

How lines are written, unless a channel sets its own format.

<a id="structfield.channels"></a>

[§](#structfield.channels)`channels: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>LogChannel</code>](struct.LogChannel.md)`>`

Where lines are written. Every channel receives every line.

<a id="structfield.path"></a>

[§](#structfield.path)`path: `[<code>PathBuf</code>](https://doc.rust-lang.org/nightly/std/path/struct.PathBuf.html)

The directory where the `daily` channel writes its files. A relative path resolves against the application’s [base path](../app/struct.App.md#structfield.base_path "field laravel::config::app::App::base_path").

<a id="structfield.days"></a>

[§](#structfield.days)`days: `[<code>usize</code>](https://doc.rust-lang.org/nightly/std/primitive.usize.html)

How many days of files the `daily` channel keeps, or `0` to keep every file.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Logging"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

### `impl Logging`

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

#### `pub fn from_env(env: &Env) -> Logging`

Read the section from the environment, starting from its defaults.

| Field      | Variable                     | Default              |
|------------|------------------------------|----------------------|
| `level`    | `RUST_LOG`, then `LOG_LEVEL` | the type’s default   |
| `format`   | `LOG_FORMAT`                 | the type’s default   |
| `channels` | read by `channels_from_env`  | `default_channels()` |
| `path`     |                              | `storage/logs`       |
| `days`     | `LOG_DAILY_DAYS`             | `14`                 |

`from_env` records invalid values and missing required values in `env`. Those problems stop the application from starting.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Logging"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

### `impl Clone for Logging`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

#### `fn clone(&self) -> Logging`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Logging"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

### `impl Debug for Logging`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Logging"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

### `impl Default for Logging`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

#### `fn default() -> Logging`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Logging"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

### `impl Eq for Logging`

<a id="impl-PartialEq-for-Logging"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

### `impl PartialEq for Logging`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

#### `fn eq(&self, other: &Logging) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Logging"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#81)

### `impl StructuralPartialEq for Logging`
