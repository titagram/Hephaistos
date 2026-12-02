> Laravel Rust 0.1.4 · `laravel::config::broadcasting::ConnectionConfig` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/broadcasting/enum.ConnectionConfig.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#99)

[laravel](../../index.md)::[config](../index.md)::[broadcasting](index.md)

# Enum ConnectionConfig 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#99)

``` rust
#[non_exhaustive]pub enum ConnectionConfig {
    Reverb(Reverb),
    Log,
    Discard,
}
```

The transport settings of a named broadcast connection.

<a id="variants"></a>

## Variants (Non-exhaustive)

Non-exhaustive enums could have additional variants added in future. Therefore, when matching against variants of non-exhaustive enums, an extra wildcard arm must be added to account for any future variants.

<a id="variant.Reverb"></a>

### Reverb([Reverb](struct.Reverb.md))

Publishes events to a Reverb server.

<a id="variant.Log"></a>

### Log

Logs each event’s name, channels, payload, and excluded socket at the `info` level, and publishes nothing.

<a id="variant.Discard"></a>

### Discard

Delivers nothing, and logs nothing.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#97)

### `impl Clone for ConnectionConfig`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#97)

#### `fn clone(&self) -> ConnectionConfig`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#97)

### `impl Debug for ConnectionConfig`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#97)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CReverb%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#109)

### `impl From<Reverb> for ConnectionConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/broadcasting.rs#110)

#### `fn from(settings: Reverb) -> ConnectionConfig`

Converts to this type from the input type.
