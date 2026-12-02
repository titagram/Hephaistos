> Laravel Rust 0.1.4 · `laravel::event::Event` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/struct.Event.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#177)

[laravel](../index.md)::[event](index.md)

# Struct Event 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#177)

``` rust
pub struct Event<T>(/* private fields */);
```

A read-only handle to an event shared by every listener of one dispatch.

`Event<T>` dereferences to `T`. Cloning an `Event<T>` copies the handle and doesn’t clone the event. An event type needs only `Send + Sync + 'static`. It doesn’t need any derive or framework trait.

``` rust
use laravel::event::Event;

struct OrderPlaced {
    id: u64,
}

async fn send_receipt(event: Event<OrderPlaced>) {
    println!("Sending the receipt for order {}", event.id);
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Event%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#195)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Event](struct.Event.md)\<T\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#196)

#### `fn clone(&self) -> Event<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Event%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#201)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Event](struct.Event.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#202)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-Event%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#188)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Event](struct.Event.md)\<T\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#189)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#190)

#### `fn deref(&self) -> &T`

Dereferences the value.
