> Laravel Rust 0.1.4 · `laravel::sms::SentSms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.SentSms.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#253)

[laravel](../index.md)::[sms](index.md)

# Struct SentSms 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#253)

``` rust
pub struct SentSms { /* private fields */ }
```

What a sender reports about a message it sent.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SentSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#257)

### `impl SentSms`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#266)

#### `pub fn id(&self) -> Option<&str>`

The provider’s ID for the message.

Returns `None` when no provider sent the message, as with the `log` sender or the fake.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SentSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

### `impl Clone for SentSms`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

#### `fn clone(&self) -> SentSms`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SentSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

### `impl Debug for SentSms`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SentSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

### `impl Default for SentSms`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

#### `fn default() -> SentSms`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-SentSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

### `impl Eq for SentSms`

<a id="impl-PartialEq-for-SentSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

### `impl PartialEq for SentSms`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

#### `fn eq(&self, other: &SentSms) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-SentSms"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#252)

### `impl StructuralPartialEq for SentSms`
