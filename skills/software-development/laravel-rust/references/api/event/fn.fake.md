> Laravel Rust 0.1.4 · `laravel::event::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#50)

[laravel](../index.md)::[event](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-events/0.1.4/source/src/event/fake.rs#50)

``` rust
pub fn fake() -> EventFake
```

Record this application’s events without broadcasting them or running their listeners.

Keep the returned handle alive while you exercise the application. Dropping the handle removes this fake, and any enclosing fake becomes active again. The newest fake controls dispatch, even when it fakes only certain types. HTTP requests, console commands, and application scopes share the same fake, but separate applications never share fake state.

A faked [`dispatch_background`](fn.dispatch_background.md "fn laravel::event::dispatch_background") records the event before it returns. Inside a database transaction, the fake records an event when the outermost transaction commits, and doesn’t record it if the transaction rolls back. The exception is [`dispatch`](fn.dispatch.md "fn laravel::event::dispatch") of an [`#[event(at_dispatch)]`](derive.Event.md "derive laravel::event::Event") event, which the fake records immediately.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.

``` rust
use laravel::{Application, event};

struct OrderPlaced {
    id: u64,
}

let app = Application::configure()
    .replace_env(laravel::config::Env::default())
    .create();

app.scope(async || {
    let events = event::fake();

    event::dispatch(OrderPlaced { id: 42 }).await.unwrap();

    events.assert_dispatched::<OrderPlaced>();
    events.assert_dispatched_where::<OrderPlaced>(|event| event.id == 42);
})
```
