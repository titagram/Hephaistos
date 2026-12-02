> Laravel Rust 0.1.4 · `laravel::broadcast::Broadcast` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/broadcast/trait.Broadcast.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#180)

[laravel](../index.md)::[broadcast](index.md)

# Trait Broadcast 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#180)

``` rust
pub trait Broadcast: __Event {
    // Required method
    fn broadcast_on(&self) -> Result<Vec<Channel>, Error>;

    // Provided methods
    fn broadcast_as(&self) -> &str { ... }
    fn broadcast_with(&self) -> Result<Value, Error> { ... }
    fn broadcast_props(&self) -> Result<Value, Error> { ... }
    fn broadcast_when(&self) -> bool { ... }
}
```

The channels, name, and payload an event broadcasts with.

Implement it for an event with `#[event(broadcast)]`. The derive supplies the default name and payload, so an implementation needs only [`broadcast_on`](#tymethod.broadcast_on "method laravel::broadcast::Broadcast::broadcast_on"). The methods run once, when the event is dispatched, not on each delivery attempt.

``` rust
use laravel::broadcast::{Broadcast, Channel};
use laravel::event::Event;

#[derive(Event)]
#[event(broadcast)]
struct OrderShipped { pub order_id: u64 }

impl Broadcast for OrderShipped {
    fn broadcast_on(&self) -> laravel::Result<Vec<Channel>> {
        Ok(vec![Channel::private(format!("orders.{}", self.order_id))?])
    }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.broadcast_on"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#186)

#### `fn broadcast_on(&self) -> Result<Vec<Channel>, Error>`

The channels to publish to. An empty list skips the broadcast.

<a id="errors"></a>

##### [§](#errors)Errors

Return an error, such as an invalid [`Channel`](struct.Channel.md "struct laravel::broadcast::Channel") name, to fail the dispatch.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.broadcast_as"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#191)

#### `fn broadcast_as(&self) -> &str`

The event name that subscribers listen for. Defaults to the attribute’s `name`, or else the struct’s name without its module path. It may be up to 200 bytes and can’t start with `pusher:`.

<a id="method.broadcast_with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#202)

#### `fn broadcast_with(&self) -> Result<Value, Error>`

The payload, a JSON object that every subscriber receives. Defaults to the event’s `pub` fields, without those marked `#[event(skip)]`.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Return an error, such as a serialization failure, to fail the dispatch. A value that isn’t an object also fails the dispatch.

<a id="method.broadcast_props"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#221)

#### `fn broadcast_props(&self) -> Result<Value, Error>`

New values for [live](../inertia/fn.on.md "fn laravel::inertia::on") Inertia props, as a JSON object keyed by prop name. Pages apply the values without reloading the props. By default, the event carries no prop values.

The values must be plain serializable data, not lazy or deferred props. The client reads a dotted key, such as `order.status`, as a nested prop. Props that don’t listen for the event ignore its values, and a listening prop that has no value in the event reloads as usual.

Every subscriber receives these values, so return only what each of them may see.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Return an error, such as a serialization failure, to fail the dispatch. A value that isn’t an object also fails the dispatch.

<a id="method.broadcast_when"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/broadcast/mod.rs#227)

#### `fn broadcast_when(&self) -> bool`

Whether to broadcast this dispatch. Defaults to `true`. The event’s listeners run either way.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
