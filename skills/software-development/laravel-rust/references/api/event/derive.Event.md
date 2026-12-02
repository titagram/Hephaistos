> Laravel Rust 0.1.4 · `laravel::event::Event` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/derive.Event.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#39)

[laravel](../index.md)::[event](index.md)

# Derive Macro Event 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#39)

``` rust
#[derive(Event)]
{
    // Attributes available to this derive:
    #[event]
}
```

Give an event type `dispatch` and `dispatch_background` methods.

`OrderPlaced { .. }.dispatch().await?` calls [`dispatch`](fn.dispatch.md "fn laravel::event::dispatch"), and `.dispatch_background()?` calls [`dispatch_background`](fn.dispatch_background.md "fn laravel::event::dispatch_background"). Those functions accept any `Send + Sync + 'static` type, so the derive adds only the two methods.

`#[event(at_dispatch)]` runs every listener of the event as soon as the event is dispatched, inside any active database transaction. It has the same effect as registering each listener with [`Dispatcher::listen_at_dispatch`](struct.Dispatcher.md#method.listen_at_dispatch "method laravel::event::Dispatcher::listen_at_dispatch"). Generic event types can’t use this option.

``` rust
use laravel::event::Event;

#[derive(Event)]
#[event(at_dispatch)]
struct OrderPlaced {
    id: u64,
}

async fn place_order() -> laravel::Result<()> {
    OrderPlaced { id: 42 }.dispatch().await?;
    OrderPlaced { id: 42 }.dispatch_background()?;
    Ok(())
}
```

[ⓘ](derive.Event.md)

``` rust
#[derive(laravel::event::Event)]
#[event(at_dispatch)]
struct Invalid<T>(T);
```
