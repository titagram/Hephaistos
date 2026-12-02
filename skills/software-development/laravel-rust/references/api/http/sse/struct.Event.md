> Laravel Rust 0.1.4 · `laravel::http::sse::Event` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/sse/struct.Event.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#231)

[laravel](../../index.md)::[http](../index.md)::[sse](index.md)

# Struct Event 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#231)

``` rust
pub struct Event { /* private fields */ }
```

One server-sent event. It holds data, usually with a name that the page listens for.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Event"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#237)

### `impl Event`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#240)

#### `pub fn new(name: impl Into<String>, data: impl Into<EventData>) -> Event`

An event with a name, which the page listens for with `EventSource::addEventListener`. When the name contains a line break, Laravel reports the error and skips the event.

<a id="method.message"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#250)

#### `pub fn message(data: impl Into<EventData>) -> Event`

An event without a name, which browsers call `message`. Data sent on its own, rather than as an `Event`, becomes an `update` event instead.

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#261)

#### `pub fn id(self, id: impl Into<String>) -> Event`

Give the event an ID. A browser that reconnects sends the last ID it received in the `Last-Event-ID` header, so the stream can resume after that event. When the ID contains a line break, Laravel reports the error and skips the event.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Event"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#229)

### `impl Clone for Event`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#229)

#### `fn clone(&self) -> Event`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Event"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#229)

### `impl Debug for Event`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#229)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CD%3E-for-Event"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#316)

### impl\<D\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<D\> for [Event](struct.Event.md)

where D: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[EventData](struct.EventData.md)\>,

Data on its own becomes an `update` event.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#317)

#### `fn from(data: D) -> Event`

Converts to this type from the input type.
