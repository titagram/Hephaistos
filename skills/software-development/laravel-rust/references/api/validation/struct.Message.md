> Laravel Rust 0.1.4 · `laravel::validation::Message` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.Message.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#23)

[laravel](../index.md)::[validation](index.md)

# Struct Message 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#23)

``` rust
pub struct Message { /* private fields */ }
```

A validation message template and its placeholder replacements.

Pass a message to [`Field::reject`](struct.Field.md#method.reject "method laravel::validation::Field::reject"), which fills in the field’s label and applies any message attached to the rule with [`Rule::message`](struct.Rule.md#method.message "method laravel::validation::Rule::message"). A replacement value is inserted as written, so placeholders inside it stay as they are.

``` rust
use laravel::validation::Message;

let message = Message::new("The :attribute must contain :prefix.")
    .with("prefix", "+44");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#38)

### `impl Message`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#40)

#### `pub fn new(template: impl Into<String>) -> Message`

Creates a message from a template, such as `"The :attribute must be a slug."`.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#71)

#### `pub fn with(self, name: &'static str, value: impl Into<String>) -> Message`

Adds a value for a placeholder. Name the placeholder without its leading colon, such as `prefix` for `:prefix`. When the same name is added twice, the first value is used.

The field placeholders `attribute`, `Attribute`, `ATTRIBUTE`, `index`, and `position` are reserved, and values added for them are ignored.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#22)

### `impl Clone for Message`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#22)

#### `fn clone(&self) -> Message`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#22)

### `impl Debug for Message`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#22)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#103)

### `impl From<&str> for Message`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#104)

#### `fn from(template: &str) -> Message`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Message"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#109)

### `impl From<String> for Message`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/messages.rs#110)

#### `fn from(template: String) -> Message`

Converts to this type from the input type.
