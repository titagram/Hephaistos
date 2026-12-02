> Laravel Rust 0.1.4 · `laravel::workflow::Step` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.Step.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#516)

[laravel](../index.md)::[workflow](index.md)

# Struct Step 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#516)

``` rust
pub struct Step<'r, W> { /* private fields */ }
```

A step’s work, name, and options, built by [`Run::step`](struct.Run.md#method.step "method laravel::workflow::Run::step").

Await the step to run the work, or to return the result that the run recorded for it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#534)

### impl\<W\> [Step](struct.Step.md)\<'\_, W\>

<a id="method.tries"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#536)

#### `pub fn tries(self, tries: u32) -> Step<'_, W>`

Set how many times the step may run, which is at least one and defaults to three.

<a id="method.backoff"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#544)

#### `pub fn backoff( self, delays: impl IntoIterator<Item = impl Into<ZonedDateTimeArithmetic>>, ) -> Step<'_, W>`

Set how long to wait before each retry, in order.

The last delay repeats once the list runs out. The default is 10 seconds, then a minute.

<a id="method.timeout"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#550)

#### `pub fn timeout(self, timeout: impl Into<ZonedDateTimeArithmetic>) -> Step<'_, W>`

Set how long one try may run. A try that runs longer fails.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#525)

### impl\<W\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Step](struct.Step.md)\<'\_, W\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#526)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#556)

### impl\<'r, W, T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [Step](struct.Step.md)\<'r, W\>

where W: [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'r, \<W as [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html)\>::[IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#associatedtype.IntoFuture): [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'r, T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) + [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'r,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#562)

#### `type Output = Result<T, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#563)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<T, Error>> + Send + 'r>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#565)

#### `fn into_future(self) -> <Step<'r, W> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
