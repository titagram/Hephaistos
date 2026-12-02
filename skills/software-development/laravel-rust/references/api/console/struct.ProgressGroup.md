> Laravel Rust 0.1.4 · `laravel::console::ProgressGroup` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.ProgressGroup.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#388)

[laravel](../index.md)::[console](index.md)

# Struct ProgressGroup 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#388)

``` rust
pub struct ProgressGroup<'a> { /* private fields */ }
```

Progress bars and spinners shown together under one heading, from [`Console::progress_group`](struct.Console.md#method.progress_group "method laravel::console::Console::progress_group").

Each bar or spinner borrows the group, so finish them before you finish the group. The group borrows the [`Console`](struct.Console.md "struct laravel::console::Console"), so no other output can run while it’s shown. Dropping an unfinished group cancels it.

If a bar or spinner in the group is cancelled or fails, the whole group ends cancelled or failed, even when you call [`finish`](#method.finish "method laravel::console::ProgressGroup::finish"). On a terminal, the group ends with a closing message that has the same marker as [`Console::success`](struct.Console.md#method.success "method laravel::console::Console::success"), [`Console::warn`](struct.Console.md#method.warn "method laravel::console::Console::warn"), or [`Console::error`](struct.Console.md#method.error "method laravel::console::Console::error"). Plain output has no animation. It writes the heading and the start and finish lines of each bar and spinner to stderr.

``` rust
let group = console.progress_group("Preparing application")?;
let assets = group.spinner("Building assets...")?;
let mut records = group.progress(3, "Importing records...")?;

for _ in 0..3 {
    records.advance(1);
}

records.finish("Records imported.")?;
assets.finish("Assets built.")?;
group.finish("Application ready.")?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#405)

### impl\<'a\> [ProgressGroup](struct.ProgressGroup.md)\<'a\>

<a id="method.spinner"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#429)

#### `pub fn spinner(&self, message: impl Into<String>) -> Result<Progress<'_>, Error>`

Start a spinner in this group, alongside the group’s other bars and spinners.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the plain start line can’t be written.

<a id="method.progress"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#440)

#### `pub fn progress( &self, total: u64, message: impl Into<String>, ) -> Result<Progress<'_>, Error>`

Start a progress bar in this group that counts up to `total`.

The [`ProgressGroup`](struct.ProgressGroup.md "struct laravel::console::ProgressGroup") documentation has an example.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the plain start line can’t be written.

<a id="method.finish"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#469)

#### `pub fn finish(self, message: impl AsRef<str>) -> Result<(), Error>`

End the group with a final message.

The group ends cancelled or failed if one of its bars or spinners did. This method doesn’t change the command’s exit status.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the final message can’t be written.

<a id="method.cancel"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#479)

#### `pub fn cancel(self, message: impl AsRef<str>) -> Result<(), Error>`

End the group as cancelled, with a final message, or as failed if one of its bars or spinners failed.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when the final message can’t be written.

<a id="method.fail"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#491)

#### `pub fn fail(self, message: impl AsRef<str>) -> Result<(), Error>`

End the group as failed, with a final message.

This method doesn’t fail the command. To fail the command, return an error or a non-zero status.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the final message can’t be written.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#396)

### `impl Debug for ProgressGroup<'_>`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#397)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#537)

### `impl Drop for ProgressGroup<'_>`

<a id="method.drop"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#538)

#### `fn drop(&mut self)`

Executes the destructor for this type. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop)

<a id="method.pin_drop"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/ops/drop.rs.html#267)

#### `fn pin_drop(self: Pin<&mut Self>)`

🔬This is a nightly-only experimental API. (`pin_ergonomics`)

Execute the destructor for this type, but different to [`Drop::drop`](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.drop "method core::ops::drop::Drop::drop"), it requires `self` to be pinned. [Read more](https://doc.rust-lang.org/nightly/core/ops/drop/trait.Drop.html#method.pin_drop)
