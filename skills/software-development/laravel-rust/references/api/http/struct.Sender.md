> Laravel Rust 0.1.4 · `laravel::http::Sender` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.Sender.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#138)

[laravel](../index.md)::[http](index.md)

# Struct Sender 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#138)

``` rust
pub struct Sender(/* private fields */);
```

Sends a [`Streamed::channel`](struct.Streamed.md#method.channel "associated function laravel::http::Streamed::channel") response’s chunks.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Sender"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#140)

### `impl Sender`

<a id="method.send"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#148)

#### `pub async fn send(&self, chunk: impl Into<Bytes>) -> Result<(), Error>`

Send a chunk. When 16 earlier chunks are still waiting for the client, `send` waits until one of them is sent.

<a id="errors"></a>

##### [§](#errors)Errors

Fails with [`ClientGone`](struct.ClientGone.md "struct laravel::http::ClientGone"), a `499`, once the client disconnects, so `?` stops the producer. [`Streamed::channel`](struct.Streamed.md#method.channel "associated function laravel::http::Streamed::channel") doesn’t report that error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sender"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#137)

### `impl Clone for Sender`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#137)

#### `fn clone(&self) -> Sender`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Sender"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#137)

### `impl Debug for Sender`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/streamed.rs#137)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
