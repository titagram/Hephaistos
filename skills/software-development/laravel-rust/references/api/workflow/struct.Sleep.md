> Laravel Rust 0.1.4 · `laravel::workflow::Sleep` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.Sleep.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#796)

[laravel](../index.md)::[workflow](index.md)

# Struct Sleep 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#796)

``` rust
pub struct Sleep<'r> { /* private fields */ }
```

A sleep, built by [`Run::sleep`](struct.Run.md#method.sleep "method laravel::workflow::Run::sleep") or [`Run::sleep_until`](struct.Run.md#method.sleep_until "method laravel::workflow::Run::sleep_until").

Await the sleep to suspend the run until the time comes.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#802)

### `impl Sleep<'_>`

<a id="method.named"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#806)

#### `pub fn named(self, name: impl Into<String>) -> Sleep<'_>`

Name the sleep, so `workflow:show` lists it by name.

A sleep that overlaps another operation needs a name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#794)

### impl\<'r\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Sleep](struct.Sleep.md)\<'r\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#794)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#856)

### impl\<'r\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [Sleep](struct.Sleep.md)\<'r\>

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#857)

#### `type Output = Result<(), Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#858)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<(), Error>> + Send + 'r>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#860)

#### `fn into_future(self) -> <Sleep<'r> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
