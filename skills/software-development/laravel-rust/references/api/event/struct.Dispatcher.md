> Laravel Rust 0.1.4 · `laravel::event::Dispatcher` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/struct.Dispatcher.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#241)

[laravel](../index.md)::[event](index.md)

# Struct Dispatcher 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#241)

``` rust
pub struct Dispatcher { /* private fields */ }
```

The application’s event listeners, registered during setup and read-only after boot.

Service providers register their listeners first. The application then discovers the `#[listener]` functions in the `app` crate, and runs its `with_events` hooks last. A listener registered twice runs twice, but the dispatcher discovers each crate only once.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Dispatcher"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#247)

### `impl Dispatcher`

<a id="method.listen"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#266)

#### `pub fn listen<E, Args, H>(&mut self, listener: H) -> &mut Dispatcher`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Listener](trait.Listener.md)\<E, Args\>,

Append a listener, and return `self` for more registrations.

The listener is an async function or closure whose first argument is the [`Event<T>`](struct.Event.md "struct laravel::event::Event"). `Inject<T>` services and `Section<T>` config sections may follow the event. The listener returns `()` or `laravel::Result<()>`.

Inside a database transaction, dispatching holds the listener until the outermost transaction commits, and discards the listener if the transaction rolls back.

``` rust
use laravel::event::{Dispatcher, Event};

struct OrderPlaced;

async fn send_receipt(_: Event<OrderPlaced>) {}

Dispatcher::default().listen(send_receipt);
```

<a id="method.listen_at_dispatch"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#291)

#### `pub fn listen_at_dispatch<E, Args, H>(&mut self, listener: H) -> &mut Dispatcher`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, H: [Listener](trait.Listener.md)\<E, Args\>,

Append a listener that runs as soon as the event is dispatched, and return `self` for more registrations.

[`dispatch`](fn.dispatch.md "fn laravel::event::dispatch") runs this listener before it returns, inside any active database transaction. The listener’s writes commit or roll back with the transaction, and the listener’s error fails the dispatch. The event’s other listeners still wait for the commit. Outside a transaction, this listener runs in registration order like any other listener.

``` rust
use laravel::event::{Dispatcher, Event};

struct OrderPlaced;

async fn reserve_stock(_: Event<OrderPlaced>) {}

Dispatcher::default().listen_at_dispatch(reserve_stock);
```

<a id="method.discover"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#343)

#### `pub fn discover(&mut self, crate_name: &str) -> &mut Dispatcher`

Append the `#[listener]` functions of the crate named `crate_name`, and return `self` for more registrations.

The listeners are appended in order of their full paths. Applications discover the `app` crate automatically, after providers register their listeners and before the `with_events` hooks run. To opt in from a package’s service provider, or from an application whose library has another name, pass `env!("CARGO_CRATE_NAME")`. Discovery finds listeners only in the crate’s compiled modules, and each dispatcher discovers a crate only once.

``` rust
laravel::Application::configure().with_events(|events, _| {
    events.discover(env!("CARGO_CRATE_NAME"));
});
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Dispatcher"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#398)

### `impl Debug for Dispatcher`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#399)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Dispatcher"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#240)

### `impl Default for Dispatcher`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/mod.rs#240)

#### `fn default() -> Dispatcher`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
