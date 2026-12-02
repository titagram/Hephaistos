> Laravel Rust 0.1.4 · `laravel::http::sse::EventData` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/sse/struct.EventData.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#325)

[laravel](../../index.md)::[http](../index.md)::[sse](index.md)

# Struct EventData 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#325)

``` rust
pub struct EventData(/* private fields */);
```

An event’s data: text, `Html`, a view, or JSON wrapped in [`Json`](../struct.Json.md "struct laravel::http::Json"). A view renders as its event is sent.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#324)

### `impl Clone for EventData`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#324)

#### `fn clone(&self) -> EventData`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#324)

### `impl Debug for EventData`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#324)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#362)

### `impl From<&str> for EventData`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#363)

#### `fn from(text: &str) -> EventData`

Converts to this type from the input type.

<a id="impl-From%3CHtml%3E-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#368)

### `impl From<Html> for EventData`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#369)

#### `fn from(html: Html) -> EventData`

Converts to this type from the input type.

<a id="impl-From%3CJson%3CT%3E%3E-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#348)

### impl\<T\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[Json](../struct.Json.md)\<T\>\> for [EventData](struct.EventData.md)

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#349)

#### `fn from(_: Json<T>) -> EventData`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#356)

### `impl From<String> for EventData`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/sse.rs#357)

#### `fn from(text: String) -> EventData`

Converts to this type from the input type.

<a id="impl-From%3CView%3E-for-EventData"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#676)

### `impl From<View> for EventData`

Converts a view into event data, which renders the view when the event is sent.

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#677)

#### `fn from(view: View) -> EventData`

Converts to this type from the input type.
