> Laravel Rust 0.1.4 · `laravel::broadcast::Member` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/struct.Member.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#20)

[laravel](../index.md)::[broadcast](index.md)

# Struct Member 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#20)

``` rust
pub struct Member { /* private fields */ }
```

A presence channel subscriber’s identity: an ID, plus information that the channel’s other subscribers see. A [`Channels::presence`](struct.Channels.md#method.presence "method laravel::broadcast::Channels::presence") handler returns it.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Member"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#25)

### `impl Member`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#41)

#### `pub fn new(id: impl Into<String>, info: impl Serialize) -> Result<Member, Error>`

Creates a member with `id` and `info`. Take both values from the authenticated user, never from the request’s input.

``` rust
use laravel::broadcast::Member;
use serde_json::json;

let member = Member::new("7", json!({ "name": "Taylor" }))?;
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails when `id` is empty, or when `info` can’t be serialized.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Member"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#19)

### `impl Clone for Member`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#19)

#### `fn clone(&self) -> Member`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Member"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#19)

### `impl Debug for Member`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/channels.rs#19)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
