> Laravel Rust 0.1.4 · `laravel::broadcast::BroadcastFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/struct.BroadcastFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#73)

[laravel](../index.md)::[broadcast](index.md)

# Struct BroadcastFake 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#73)

``` rust
pub struct BroadcastFake { /* private fields */ }
```

The broadcasts recorded since [`fake()`](fn.fake.md "fn laravel::broadcast::fake") returned this handle, with assertions by event type or name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-BroadcastFake"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#77)

### `impl BroadcastFake`

<a id="method.broadcasted"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#79)

#### `pub fn broadcasted<E>(&self) -> Vec<Broadcasted>`

where E: [Broadcast](trait.Broadcast.md),

Return the recorded broadcasts of event `E`, oldest first.

<a id="method.broadcast_named"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#92)

#### `pub fn broadcast_named(&self, name: &str) -> Vec<Broadcasted>`

Return the recorded broadcasts with this event name, oldest first.

The result includes broadcasts of events and messages sent with [`send`](struct.PendingChannel.md#method.send "method laravel::broadcast::PendingChannel::send").

<a id="method.assert_broadcasted"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#107)

#### `pub fn assert_broadcasted<E>(&self) -> &BroadcastFake`

where E: [Broadcast](trait.Broadcast.md),

Assert that event `E` was broadcast at least once.

<a id="panics"></a>

##### [§](#panics)Panics

Panics if no broadcast of this type was recorded, listing the recorded broadcasts.

<a id="method.assert_broadcasted_where"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#123)

#### `pub fn assert_broadcasted_where<E>( &self, predicate: impl Fn(&Broadcasted) -> bool, ) -> &BroadcastFake`

where E: [Broadcast](trait.Broadcast.md),

Assert that a broadcast of event `E` matches the predicate.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics if no recorded broadcast matches, listing the payloads of this type’s broadcasts.

<a id="method.assert_broadcasted_times"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#140)

#### `pub fn assert_broadcasted_times<E>(&self, expected: usize) -> &BroadcastFake`

where E: [Broadcast](trait.Broadcast.md),

Assert that event `E` was broadcast exactly `expected` times.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the count differs, listing the recorded broadcasts.

<a id="method.assert_not_broadcasted"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#157)

#### `pub fn assert_not_broadcasted<E>(&self) -> &BroadcastFake`

where E: [Broadcast](trait.Broadcast.md),

Assert that event `E` wasn’t broadcast.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics if this event was broadcast.

<a id="method.assert_nothing_broadcasted"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#167)

#### `pub fn assert_nothing_broadcasted(&self) -> &BroadcastFake`

Assert that nothing was broadcast, neither events nor messages.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics if any broadcast was recorded, listing them.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-BroadcastFake"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#182)

### `impl Debug for BroadcastFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/broadcast/fake.rs#183)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
