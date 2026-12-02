> Laravel Rust 0.1.4 · `laravel::mail::resend::Template` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/resend/struct.Template.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#37)

[laravel](../../index.md)::[mail](../index.md)::[resend](index.md)

# Struct Template 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#37)

``` rust
pub struct Template { /* private fields */ }
```

A published Resend template that supplies the email’s body, with its variables.

If the message also sets an HTML or text body, the send fails. Resend uses the template’s subject and reply-to address unless the message sets them. The sender is always the message’s `from` or `MAIL_FROM_ADDRESS`, never the template’s sender.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Template"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#43)

### `impl Template`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#45)

#### `pub fn new(id: impl Into<String>) -> Template`

Use the template with this ID or alias.

<a id="method.variable"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#54)

#### `pub fn variable( self, key: impl Into<String>, value: impl Into<Value>, ) -> Template`

Set a template variable to a string or a number.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Template"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

### `impl Clone for Template`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

#### `fn clone(&self) -> Template`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Template"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

### `impl Debug for Template`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Template](struct.Template.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<Template, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-PartialEq-for-Template"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

### `impl PartialEq for Template`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

#### `fn eq(&self, other: &Template) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Template"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

### `impl Serialize for Template`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Template"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#36)

### `impl StructuralPartialEq for Template`

<a id="impl-TransportOption-for-Template"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#60)

### `impl TransportOption for Template`

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#61)

#### `const NAME: &'static str = "resend.template"`

The name the email stores the option under. Prefix it with the transport’s name.
