> Laravel Rust 0.1.4 · `laravel::console::Progress` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.Progress.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#33)

[laravel](../index.md)::[console](index.md)

# Struct Progress 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#33)

``` rust
pub struct Progress<'a> { /* private fields */ }
```

A spinner or progress bar on stderr, from [`Console::spinner`](struct.Console.md#method.spinner "method laravel::console::Console::spinner") or [`Console::progress`](struct.Console.md#method.progress "method laravel::console::Console::progress").

End it with [`finish`](#method.finish "method laravel::console::Progress::finish"), [`cancel`](#method.cancel "method laravel::console::Progress::cancel"), or [`fail`](#method.fail "method laravel::console::Progress::fail"). Dropping it unfinished clears the animation and writes a cancellation message. It borrows the [`Console`](struct.Console.md "struct laravel::console::Console"), so no other output or prompt can run while it’s shown.

Redirected stderr, tests, `NO_COLOR`, and `--no-interaction` get no animation. Instead, the console writes a plain line when the progress starts and another when it ends. `-q` suppresses both lines.

``` rust
let mut progress = console.progress(3, "Importing records...")?;

for _ in 0..3 {
    // Import a record here...
    progress.advance(1);
}

progress.finish("Imported three records.")?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#201)

### impl\<'a\> [Progress](struct.Progress.md)\<'a\>

<a id="method.advance"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#220)

#### `pub fn advance(&mut self, amount: u64)`

Add `amount` to the bar’s count, up to its total. Does nothing for a spinner.

<a id="method.message"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#236)

#### `pub fn message(&mut self, message: impl Into<String>) -> &mut Progress<'a>`

Change the label shown next to the bar or spinner.

Plain output still writes only the start and finish lines.

``` rust
let mut progress = console.progress(3, "Importing...")?;

progress.message("Importing users").hint("Saving profiles...");
progress.finish("Imported.")?;
```

<a id="method.hint"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#245)

#### `pub fn hint(&mut self, hint: impl Into<String>) -> &mut Progress<'a>`

Show a muted hint below the bar or spinner. An empty string clears it.

See [`message`](#method.message "method laravel::console::Progress::message") for an example.

<a id="method.position"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#253)

#### `pub fn position(&self) -> u64`

The current completed count, or zero for a spinner.

<a id="method.length"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#259)

#### `pub fn length(&self) -> Option<u64>`

The total count, or `None` for a spinner.

<a id="method.finish"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#268)

#### `pub fn finish(self, message: impl AsRef<str>) -> Result<(), Error>`

End the bar or spinner as a success, with a final message.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the plain finish line can’t be written.

<a id="method.cancel"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#279)

#### `pub fn cancel(self, message: impl AsRef<str>) -> Result<(), Error>`

End the bar or spinner as cancelled, with a final message.

This method doesn’t change the command’s exit status.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the plain finish line can’t be written.

<a id="method.fail"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#291)

#### `pub fn fail(self, message: impl AsRef<str>) -> Result<(), Error>`

End the bar or spinner as failed, with a final message.

This method doesn’t fail the command. To fail the command, return an error or a non-zero status.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the plain finish line can’t be written.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#38)

### `impl Debug for Progress<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#39)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#326)

### `impl Drop for Progress<'_>`

<a id="method.drop"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#327)

#### `fn drop(&mut self)`

Executes the destructor for this type. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop)

<a id="method.pin_drop"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/ops/drop.rs.html#267)

#### `fn pin_drop(self: Pin<&mut Self>)`

🔬This is a nightly-only experimental API. (`pin_ergonomics`)

Execute the destructor for this type, but different to [`Drop::drop`](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop "method core::ops::drop::Drop::drop"), it requires `self` to be pinned. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.pin_drop)
