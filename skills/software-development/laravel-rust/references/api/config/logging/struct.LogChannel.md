> Laravel Rust 0.1.4 · `laravel::config::logging::LogChannel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/logging/struct.LogChannel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#245)

[laravel](../../index.md)::[config](../index.md)::[logging](index.md)

# Struct LogChannel 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#245)

``` rust
pub struct LogChannel {
    pub destination: Destination,
    pub level: Option<LogLevel>,
    pub format: Option<LogFormat>,
}
```

A destination for log lines, with its own level and format when they differ from the defaults.

<a id="fields"></a>

## Fields

<a id="structfield.destination"></a>

[§](#structfield.destination)`destination: `[<code>Destination</code>](enum.Destination.md)

Where the channel writes.

<a id="structfield.level"></a>

[§](#structfield.level)`level: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>LogLevel</code>](struct.LogLevel.md)`>`

The channel’s level, or `None` to use [`Logging::level`](struct.Logging.md#structfield.level "field laravel::config::logging::Logging::level").

<a id="structfield.format"></a>

[§](#structfield.format)`format: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>LogFormat</code>](enum.LogFormat.md)`>`

The channel’s format, or `None` to use [`Logging::format`](struct.Logging.md#structfield.format "field laravel::config::logging::Logging::format").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-LogChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#281)

### `impl LogChannel`

<a id="method.stderr"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#284)

#### `pub const fn stderr() -> LogChannel`

Returns a channel that writes to standard error, where process managers and containers collect logs.

<a id="method.stdout"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#289)

#### `pub const fn stdout() -> LogChannel`

Returns a channel that writes to standard output.

<a id="method.daily"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#295)

#### `pub const fn daily() -> LogChannel`

Returns a channel that writes one file per day in [`Logging::path`](struct.Logging.md#structfield.path "field laravel::config::logging::Logging::path"), and keeps [`Logging::days`](struct.Logging.md#structfield.days "field laravel::config::logging::Logging::days") of them.

<a id="method.laravel_cloud_socket"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#302)

#### `pub const fn laravel_cloud_socket() -> LogChannel`

Returns a channel that writes to [Laravel Cloud](https://cloud.laravel.com)’s socket, for Laravel Cloud’s Logs page. Its lines are always the `json` format’s, whatever the channel’s format.

<a id="method.level"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#332)

#### `pub fn level(self, level: &str) -> LogChannel`

Sets the channel’s level or filter, such as `warn`, instead of the default level. The channel then writes only lines at that level and above, or lines that match the filter.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `level` isn’t a level or filter. Config files run when the application starts, so this panic happens at startup, not while the application serves requests.

<a id="method.format"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#342)

#### `pub const fn format(self, format: LogFormat) -> LogChannel`

Sets the channel’s format, instead of the default format.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-LogChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#243)

### `impl Clone for LogChannel`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#243)

#### `fn clone(&self) -> LogChannel`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-LogChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#243)

### `impl Debug for LogChannel`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#243)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-LogChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#243)

### `impl Eq for LogChannel`

<a id="impl-FromStr-for-LogChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#349)

### `impl FromStr for LogChannel`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#350)

#### `type Err = UnknownValue`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#352)

#### `fn from_str(value: &str) -> Result<LogChannel, <LogChannel as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-PartialEq-for-LogChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#243)

### `impl PartialEq for LogChannel`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#243)

#### `fn eq(&self, other: &LogChannel) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-LogChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#243)

### `impl StructuralPartialEq for LogChannel`
