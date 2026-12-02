> Laravel Rust 0.1.4 · `laravel::console::Shutdown` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.Shutdown.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#557)

[laravel](../index.md)::[console](index.md)

# Struct Shutdown 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#557)

``` rust
pub struct Shutdown(/* private fields */);
```

A handle returned by [`Console::trap_shutdown`](struct.Console.md#method.trap_shutdown "method laravel::console::Console::trap_shutdown") that reports when Ctrl+C or `SIGTERM` has been received.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Shutdown"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#559)

### `impl Shutdown`

<a id="method.is_requested"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#562)

#### `pub fn is_requested(&self) -> bool`

Return whether a shutdown signal has been received.

<a id="method.wait"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#567)

#### `pub async fn wait(&self)`

Wait until a shutdown signal is received.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Shutdown"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#556)

### `impl Clone for Shutdown`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#556)

#### `fn clone(&self) -> Shutdown`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Shutdown"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#556)

### `impl Debug for Shutdown`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#556)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
