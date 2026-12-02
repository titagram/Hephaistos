> Laravel Rust 0.1.4 · `laravel::event::EventFake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/struct.EventFake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#66)

[laravel](../index.md)::[event](index.md)

# Struct EventFake 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#66)

``` rust
pub struct EventFake { /* private fields */ }
```

An active event fake and its typed dispatch assertions.

The handle isn’t cloneable, because its lifetime decides when the fake is active. The fake keeps the dispatched events until this handle and every event snapshot are dropped. Event types don’t need `Clone`, `Debug`, or serialization implementations.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-EventFake"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#70)

### `impl EventFake`

<a id="method.only"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#91)

#### `pub fn only<E>(self) -> EventFake`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Fake only the selected event types.

Events of other types run their listeners normally, and the fake doesn’t record them. The first call switches the fake from all events to a selection, and each later call adds a type. Configure the selection before you dispatch events.

``` rust
let events = event::fake()
    .only::<OrderPlaced>()
    .only::<OrderCancelled>();
```

<a id="method.except"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#117)

#### `pub fn except<E>(self) -> EventFake`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Fake every event type except this one.

Events of the excluded types run their listeners normally, and the fake doesn’t record them. Each later call excludes another type. Configure the selection before you dispatch events.

``` rust
let events = event::fake().except::<OrderShipped>();
```

<a id="method.dispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#126)

#### `pub fn dispatched<E>(&self) -> Vec<Event<E>>`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Return a snapshot of the recorded events of this exact type, in dispatch order.

The snapshot clones the shared \[`Event`\] handles, never the events themselves, and stays valid after the fake is dropped. Use it for assertions that the built-in ones don’t cover.

<a id="method.assert_dispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#143)

#### `pub fn assert_dispatched<E>(&self) -> &EventFake`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that at least one event of this exact type was dispatched.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when no event of this type was recorded. The message names the expected event type and the recorded event types.

<a id="method.assert_dispatched_where"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#162)

#### `pub fn assert_dispatched_where<E>( &self, predicate: impl Fn(&E) -> bool, ) -> &EventFake`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that at least one event of this type satisfies the predicate.

The predicate receives `&E` and runs outside the recording lock, so it may inspect this fake or call application helpers.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when no matching event was recorded, or if the predicate panics.

<a id="method.assert_dispatched_times"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#180)

#### `pub fn assert_dispatched_times<E>(&self, expected: usize) -> &EventFake`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that events of this type were dispatched exactly `expected` times, which may be zero.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the count differs. The message names the event type, the expected count, and the actual count.

<a id="method.assert_not_dispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#197)

#### `pub fn assert_not_dispatched<E>(&self) -> &EventFake`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that this exact event type wasn’t dispatched.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when one or more events of this type were recorded.

<a id="method.assert_not_dispatched_where"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#211)

#### `pub fn assert_not_dispatched_where<E>( &self, predicate: impl Fn(&E) -> bool, ) -> &EventFake`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Assert that no event of this type satisfies the predicate.

Other events of the same type may still have been dispatched. The predicate receives `&E` and runs outside the recording lock, as it does for [`assert_dispatched_where`](#method.assert_dispatched_where "method laravel::event::EventFake::assert_dispatched_where").

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when a matching event was recorded, or if the predicate panics.

<a id="method.assert_nothing_dispatched"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#232)

#### `pub fn assert_nothing_dispatched(&self) -> &EventFake`

Assert that this fake recorded no events of any type.

A fake created with [`only`](#method.only "method laravel::event::EventFake::only") or [`except`](#method.except "method laravel::event::EventFake::except") checks only the event types it fakes.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when any event was recorded. The message names the recorded event types.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-EventFake"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#255)

### `impl Debug for EventFake`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#256)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
