> Laravel Rust 0.1.4 · `laravel::process::Chunks` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/struct.Chunks.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#320)

[laravel](../index.md)::[process](index.md)

# Struct Chunks 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#320)

``` rust
pub struct Chunks(/* private fields */);
```

A [`Stream`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html "trait laravel::stream::Stream") of a running process’s [`Output`](struct.Output.md "struct laravel::process::Output"), one chunk at a time.

Read the stream with [`StreamExt`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.StreamExt.html "trait laravel::stream::StreamExt"), in a loop or with `select!`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Chunks"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#330)

### `impl Debug for Chunks`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#331)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Stream-for-Chunks"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#322)

### `impl Stream for Chunks`

<a id="associatedtype.Item"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#323)

#### `type Item = Output`

Values yielded by the stream.

<a id="method.poll_next"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/running.rs#325)

#### `fn poll_next( self: Pin<&mut Chunks>, cx: &mut Context<'_>, ) -> Poll<Option<Output>>`

Attempt to pull out the next value of this stream, registering the current task for wakeup if the value is not yet available, and returning `None` if the stream is exhausted. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html#tymethod.poll_next)

<a id="method.size_hint"></a>

[Source](https://docs.rs/futures-core/0.3.34/x86_64-unknown-linux-gnu/src/futures_core/stream.rs.html#105)

#### `fn size_hint(&self) -> (usize, Option<usize>)`

Returns the bounds on the remaining length of the stream. [Read more](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html#method.size_hint)
