> Laravel Rust 0.1.4 · `laravel::http::sse::Sender` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/sse/struct.Sender.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#167)

[laravel](../../index.md)::[http](../index.md)::[sse](index.md)

# Struct Sender 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#167)

``` rust
pub struct Sender(/* private fields */);
```

Sends an [`EventStream::channel`](struct.EventStream.md#method.channel "associated function laravel::http::sse::EventStream::channel") response’s events.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Sender"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#169)

### `impl Sender`

<a id="method.send"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#177)

#### `pub async fn send(&self, event: impl Into<Event>) -> Result<(), Error>`

Send an [`Event`](struct.Event.md "struct laravel::http::sse::Event"), or data for an `update` event. When 16 earlier events are still waiting for the client, `send` waits until one of them is sent.

<a id="errors"></a>

##### [§](#errors)Errors

Fails with [`ClientGone`](../struct.ClientGone.md "struct laravel::http::ClientGone"), a `499`, once the client disconnects, so `?` stops the producer. [`EventStream::channel`](struct.EventStream.md#method.channel "associated function laravel::http::sse::EventStream::channel") doesn’t report that error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sender"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#166)

### `impl Clone for Sender`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#166)

#### `fn clone(&self) -> Sender`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Sender"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#166)

### `impl Debug for Sender`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#166)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
