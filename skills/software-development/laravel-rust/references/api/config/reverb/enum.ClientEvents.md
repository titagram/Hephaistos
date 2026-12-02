> Laravel Rust 0.1.4 · `laravel::config::reverb::ClientEvents` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/reverb/enum.ClientEvents.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#206)

[laravel](../../index.md)::[config](../index.md)::[reverb](index.md)

# Enum ClientEvents 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#206)

``` rust
pub enum ClientEvents {
    All,
    Members,
    None,
}
```

Which browsers may send client events, the `client-` events that Echo’s `whisper` sends to the other subscribers of a channel.

<a id="variants"></a>

## Variants

<a id="variant.All"></a>

### All

Any connection, even one that isn’t subscribed to the channel.

<a id="variant.Members"></a>

### Members

Connections subscribed to the channel. The server adds the sender’s presence `user_id` to the event, when it has one.

<a id="variant.None"></a>

### None

No connection. The server answers each client event with an error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ClientEvents"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

### `impl Clone for ClientEvents`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

#### `fn clone(&self) -> ClientEvents`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-ClientEvents"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

### `impl Copy for ClientEvents`

<a id="impl-Debug-for-ClientEvents"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

### `impl Debug for ClientEvents`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-ClientEvents"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

### `impl Default for ClientEvents`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

#### `fn default() -> ClientEvents`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-ClientEvents"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

### `impl Eq for ClientEvents`

<a id="impl-FromStr-for-ClientEvents"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#217)

### `impl FromStr for ClientEvents`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#218)

#### `type Err = String`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#220)

#### `fn from_str(value: &str) -> Result<ClientEvents, <ClientEvents as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-PartialEq-for-ClientEvents"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

### `impl PartialEq for ClientEvents`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

#### `fn eq(&self, other: &ClientEvents) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-ClientEvents"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/reverb.rs#205)

### `impl StructuralPartialEq for ClientEvents`
