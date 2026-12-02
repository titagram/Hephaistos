> Laravel Rust 0.1.4 · `laravel::broadcast::Channel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/struct.Channel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#65)

[laravel](../index.md)::[broadcast](index.md)

# Struct Channel 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#65)

``` rust
pub struct Channel { /* private fields */ }
```

A channel to broadcast on. The constructors take the name without its `private-` or `presence-` prefix, such as `orders.42`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Channel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#91)

### `impl Channel`

<a id="method.public"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#98)

#### `pub fn public(name: impl Into<String>) -> Result<Channel, Error>`

Creates a channel that anyone may subscribe to.

<a id="errors"></a>

##### [§](#errors)Errors

Fails for an empty name, a name with an invalid character, or a name longer than 200 bytes.

<a id="method.private"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#108)

#### `pub fn private(name: impl Into<String>) -> Result<Channel, Error>`

Creates a private channel, whose subscriptions require authorization.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails for an empty name, a name with an invalid character, or a name longer than 200 bytes once its `private-` prefix is added.

<a id="method.presence"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#119)

#### `pub fn presence(name: impl Into<String>) -> Result<Channel, Error>`

Creates a presence channel, whose subscriptions require authorization and whose subscribers see each other’s member information.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails for an empty name, a name with an invalid character, or a name longer than 200 bytes once its `presence-` prefix is added.

<a id="method.kind"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#140)

#### `pub fn kind(&self) -> ChannelKind`

Who may subscribe to the channel.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#145)

#### `pub fn name(&self) -> &str`

The channel’s name, without its `private-` or `presence-` prefix.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Channel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#64)

### `impl Clone for Channel`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#64)

#### `fn clone(&self) -> Channel`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Channel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#64)

### `impl Debug for Channel`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#64)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Channel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#64)

### `impl Eq for Channel`

<a id="impl-From%3CChannel%3E-for-LiveChannel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#639)

### `impl From<Channel> for LiveChannel`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#640)

#### `fn from(channel: Channel) -> LiveChannel`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Channel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#64)

### `impl PartialEq for Channel`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#64)

#### `fn eq(&self, other: &Channel) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Channel"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#64)

### `impl StructuralPartialEq for Channel`
