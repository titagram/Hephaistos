> Laravel Rust 0.1.4 · `laravel::config::logging::LogLevel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/logging/struct.LogLevel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#142)

[laravel](../../index.md)::[config](../index.md)::[logging](index.md)

# Struct LogLevel 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#142)

``` rust
pub struct LogLevel(/* private fields */);
```

What’s logged, as a level or as a filter of levels per module.

Parsing checks the value, so a typo stops the application instead of silencing the logs. Besides `tracing`’s levels, `LogLevel` accepts syslog names: `notice` means `info`, `warning` means `warn`, and `critical`, `alert`, and `emergency` mean `error`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#144)

### `impl LogLevel`

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#147)

#### `pub fn as_str(&self) -> &str`

Returns the level or filter, as written.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#141)

### `impl Clone for LogLevel`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#141)

#### `fn clone(&self) -> LogLevel`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#141)

### `impl Debug for LogLevel`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#141)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#157)

### `impl Default for LogLevel`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#158)

#### `fn default() -> LogLevel`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Display-for-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#213)

### `impl Display for LogLevel`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#214)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#141)

### `impl Eq for LogLevel`

<a id="impl-FromStr-for-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#165)

### `impl FromStr for LogLevel`

Parses a level or filter. Each directive without a `=` must be a level, because `tracing` would read a typo such as `verbose` as the name of a module, and log nothing else.

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#166)

#### `type Err = InvalidLogLevel`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#168)

#### `fn from_str(filter: &str) -> Result<LogLevel, <LogLevel as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-PartialEq-for-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#141)

### `impl PartialEq for LogLevel`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#141)

#### `fn eq(&self, other: &LogLevel) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-LogLevel"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#141)

### `impl StructuralPartialEq for LogLevel`
