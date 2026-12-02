> Laravel Rust 0.1.4 · `laravel::foundation::LogGuard` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/struct.LogGuard.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#107)

[laravel](../index.md)::[foundation](index.md)

# Struct LogGuard 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#107)

``` rust
pub struct LogGuard { /* private fields */ }
```

Keeps the logger writing until it’s dropped.

Background threads write the log lines, and dropping the guard flushes them. With the `opentelemetry` feature, dropping the guard also exports the spans that are still waiting. Hold the guard for as long as the application runs.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-LogGuard"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#105)

### `impl Debug for LogGuard`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#105)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Drop-for-LogGuard"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#116)

### `impl Drop for LogGuard`

Available on **crate feature `opentelemetry`** only.

<a id="method.drop"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#117)

#### `fn drop(&mut self)`

Executes the destructor for this type. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop)

<a id="method.pin_drop"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/ops/drop.rs.html#267)

#### `fn pin_drop(self: Pin<&mut Self>)`

🔬This is a nightly-only experimental API. (`pin_ergonomics`)

Execute the destructor for this type, but different to [`Drop::drop`](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop "method core::ops::drop::Drop::drop"), it requires `self` to be pinned. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.pin_drop)
