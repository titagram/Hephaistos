> Laravel Rust 0.1.4 · `laravel::console::ProgressUpdate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.ProgressUpdate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#28)

[laravel](../index.md)::[console](index.md)

# Struct ProgressUpdate 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#28)

``` rust
pub struct ProgressUpdate { /* private fields */ }
```

A handle for changing the label and hint of the bar that [`Console::progress_each`](struct.Console.md#method.progress_each "method laravel::console::Console::progress_each") advances.

`progress_each` passes a handle to each callback by value, so the callback can move it into an async block. The bar advances and ends on its own, and changes made after it ends do nothing.

``` rust
let tables = ["users", "orders"];

console
    .progress_each("Importing records", tables, |table, mut progress| async move {
        progress.message(format!("Importing {table}")).hint("Reading rows...");
        // Import the table here...
        Ok(())
    })
    .await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ProgressUpdate"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#45)

### `impl ProgressUpdate`

<a id="method.message"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#70)

#### `pub fn message(&mut self, message: impl Into<String>) -> &mut ProgressUpdate`

Change the label shown next to the bar.

Plain output still writes only the start and finish lines.

<a id="method.hint"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#78)

#### `pub fn hint(&mut self, hint: impl Into<String>) -> &mut ProgressUpdate`

Show a muted hint below the bar. An empty string clears it.

See [`ProgressUpdate`](struct.ProgressUpdate.md "struct laravel::console::ProgressUpdate") for an example.

<a id="method.position"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#86)

#### `pub fn position(&self) -> u64`

The number of items that have finished. The count doesn’t include the item that the current callback is processing.

<a id="method.length"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#93)

#### `pub fn length(&self) -> Option<u64>`

The total number of items. This is always `Some`, because `progress_each` requires an iterator that knows its exact length.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ProgressUpdate"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#171)

### `impl Debug for ProgressUpdate`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress/update.rs#172)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
