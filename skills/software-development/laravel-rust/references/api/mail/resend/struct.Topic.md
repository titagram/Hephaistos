> Laravel Rust 0.1.4 · `laravel::mail::resend::Topic` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/resend/struct.Topic.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#68)

[laravel](../../index.md)::[mail](../index.md)::[resend](index.md)

# Struct Topic 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#68)

``` rust
pub struct Topic { /* private fields */ }
```

The Resend topic the email belongs to.

Resend sends the email only to contacts who haven’t opted out of the topic.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#72)

### `impl Topic`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#74)

#### `pub fn new(id: impl Into<String>) -> Topic`

Use the topic with this ID.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

### `impl Clone for Topic`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

#### `fn clone(&self) -> Topic`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

### `impl Debug for Topic`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Topic](struct.Topic.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<Topic, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Eq-for-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

### `impl Eq for Topic`

<a id="impl-PartialEq-for-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

### `impl PartialEq for Topic`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

#### `fn eq(&self, other: &Topic) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

### `impl Serialize for Topic`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#67)

### `impl StructuralPartialEq for Topic`

<a id="impl-TransportOption-for-Topic"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#79)

### `impl TransportOption for Topic`

<a id="associatedconstant.NAME"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/mail/resend.rs#80)

#### `const NAME: &'static str = "resend.topic"`

The name the email stores the option under. Prefix it with the transport’s name.
