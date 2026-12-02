> Laravel Rust 0.1.4 · `laravel::sms::Sms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.Sms.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#180)

[laravel](../index.md)::[sms](index.md)

# Struct Sms 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#180)

``` rust
pub struct Sms { /* private fields */ }
```

A checked text message, as a sender receives it, with its recipient in E.164 form.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#187)

### `impl Sms`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#193)

#### `pub fn id(&self) -> &str`

The message’s ID, a time-ordered UUID that stays the same across a queued message’s retries.

The `telnyx` sender sends the ID as the request’s idempotency key.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#203)

#### `pub fn from(&self) -> Option<&str>`

The number or sender ID that the message comes from.

This is the message’s own `from`, or else the sender’s `from` setting, or else `SMS_FROM`. Returns `None` when the provider picks the sender itself, such as with a Telnyx messaging profile.

<a id="method.to"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#209)

#### `pub const fn to(&self) -> &PhoneNumber`

The recipient, in E.164 form.

<a id="method.text"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#215)

#### `pub fn text(&self) -> &str`

The message’s text.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#179)

### `impl Clone for Sms`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#179)

#### `fn clone(&self) -> Sms`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#179)

### `impl Debug for Sms`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#179)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#179)

### `impl Eq for Sms`

<a id="impl-PartialEq-for-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#179)

### `impl PartialEq for Sms`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#179)

#### `fn eq(&self, other: &Sms) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Sms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#179)

### `impl StructuralPartialEq for Sms`
