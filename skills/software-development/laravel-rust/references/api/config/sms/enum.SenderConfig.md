> Laravel Rust 0.1.4 · `laravel::config::sms::SenderConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/sms/enum.SenderConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#113)

[laravel](../../index.md)::[config](../index.md)::[sms](index.md)

# Enum SenderConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#113)

``` rust
#[non_exhaustive]pub enum SenderConfig {
    Telnyx(Telnyx),
    Log,
}
```

How a named sender sends messages.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Telnyx"></a>

### Telnyx([Telnyx](struct.Telnyx.md))

Sends messages through Telnyx’s messaging API.

<a id="variant.Log"></a>

### Log

Writes messages to the application’s log, and sends nothing. The sender logs each message’s `from` value, recipient, and ID at the `info` level, and its text at the `debug` level.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SenderConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#111)

### `impl Clone for SenderConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#111)

#### `fn clone(&self) -> SenderConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SenderConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#111)

### `impl Debug for SenderConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#111)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CTelnyx%3E-for-SenderConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#218)

### `impl From<Telnyx> for SenderConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/sms.rs#219)

#### `fn from(sender: Telnyx) -> SenderConfig`

Converts to this type from the input type.
