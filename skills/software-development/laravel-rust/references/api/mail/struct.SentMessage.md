> Laravel Rust 0.1.4 · `laravel::mail::SentMessage` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.SentMessage.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#328)

[laravel](../index.md)::[mail](index.md)

# Struct SentMessage 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#328)

``` rust
pub struct SentMessage { /* private fields */ }
```

What a transport reports after the provider accepts an email.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SentMessage"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#332)

### `impl SentMessage`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#336)

#### `pub fn new(id: impl Into<String>) -> SentMessage`

Report a sent email with the provider’s message ID.

Use `SentMessage::default()` when the provider returns no ID.

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#345)

#### `pub fn id(&self) -> Option<&str>`

The provider’s message ID, such as Resend’s email ID or SES’s `MessageId`.

Returns `None` when the provider returned no ID, for the `log` mailer, and for a send that [`fake`](fn.fake.md "fn laravel::mail::fake") recorded.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SentMessage"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

### `impl Clone for SentMessage`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

#### `fn clone(&self) -> SentMessage`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SentMessage"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

### `impl Debug for SentMessage`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SentMessage"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

### `impl Default for SentMessage`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

#### `fn default() -> SentMessage`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-SentMessage"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

### `impl Eq for SentMessage`

<a id="impl-PartialEq-for-SentMessage"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

### `impl PartialEq for SentMessage`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

#### `fn eq(&self, other: &SentMessage) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-SentMessage"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/email.rs#327)

### `impl StructuralPartialEq for SentMessage`
