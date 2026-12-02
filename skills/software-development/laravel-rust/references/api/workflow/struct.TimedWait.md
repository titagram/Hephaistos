> Laravel Rust 0.1.4 · `laravel::workflow::TimedWait` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/struct.TimedWait.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#946)

[laravel](../index.md)::[workflow](index.md)

# Struct TimedWait 

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#946)

``` rust
pub struct TimedWait<'r, T> { /* private fields */ }
```

A wait with a timeout, built by [`Wait::timeout`](struct.Wait.md#method.timeout "method laravel::workflow::Wait::timeout").

Awaiting it returns `Some(value)` if a resume comes first, or `None` if the time passes first.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#944)

### impl\<'r, T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [TimedWait](struct.TimedWait.md)\<'r, T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#944)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#951)

### impl\<'r, T\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [TimedWait](struct.TimedWait.md)\<'r, T\>

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'r,

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#952)

#### `type Output = Result<Option<T>, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#953)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<Option<T>, Error>> + Send + 'r>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-workflow/0.1.4/source/src/workflow/run.rs#955)

#### `fn into_future(self) -> <TimedWait<'r, T> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
