> Laravel Rust 0.1.4 · `laravel::mail::Body` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.Body.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#334)

[laravel](../index.md)::[mail](index.md)

# Struct Body 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#334)

``` rust
pub struct Body(/* private fields */);
```

An email body, either a view that renders with the email or text that is sent as it is.

`View`, `Html`, `String`, `&String`, and `&str` convert into a body.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#333)

### `impl Clone for Body`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#333)

#### `fn clone(&self) -> Body`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#367)

### `impl Debug for Body`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#368)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26String%3E-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#395)

### `impl From<&String> for Body`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#396)

#### `fn from(text: &String) -> Body`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#401)

### `impl From<&str> for Body`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#402)

#### `fn from(text: &str) -> Body`

Converts to this type from the input type.

<a id="impl-From%3CHtml%3E-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#383)

### `impl From<Html> for Body`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#384)

#### `fn from(html: Html) -> Body`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#389)

### `impl From<String> for Body`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#390)

#### `fn from(text: String) -> Body`

Converts to this type from the input type.

<a id="impl-From%3CView%3E-for-Body"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#377)

### `impl From<View> for Body`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/message.rs#378)

#### `fn from(view: View) -> Body`

Converts to this type from the input type.
