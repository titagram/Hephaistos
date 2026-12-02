> Laravel Rust 0.1.4 · `laravel::config::logging::LogFormat` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/logging/enum.LogFormat.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#221)

[laravel](../../index.md)::[config](../index.md)::[logging](index.md)

# Enum LogFormat 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#221)

``` rust
pub enum LogFormat {
    Text,
    Json,
}
```

How each log line is written.

<a id="variants"></a>

## Variants

<a id="variant.Text"></a>

### Text

Writes one readable line per event, for people.

<a id="variant.Json"></a>

### Json

Writes one JSON object per line, for log aggregators.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-LogFormat"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

### `impl Clone for LogFormat`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

#### `fn clone(&self) -> LogFormat`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-LogFormat"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

### `impl Copy for LogFormat`

<a id="impl-Debug-for-LogFormat"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

### `impl Debug for LogFormat`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-LogFormat"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

### `impl Default for LogFormat`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

#### `fn default() -> LogFormat`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-LogFormat"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

### `impl Eq for LogFormat`

<a id="impl-FromStr-for-LogFormat"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#229)

### `impl FromStr for LogFormat`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#230)

#### `type Err = UnknownValue`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#232)

#### `fn from_str(value: &str) -> Result<LogFormat, <LogFormat as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-PartialEq-for-LogFormat"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

### `impl PartialEq for LogFormat`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

#### `fn eq(&self, other: &LogFormat) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-LogFormat"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/logging.rs#220)

### `impl StructuralPartialEq for LogFormat`
