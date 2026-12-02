> Laravel Rust 0.1.4 · `laravel::event::listener` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/event/attr.listener.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#29)

[laravel](../index.md)::[event](index.md)

# Attribute Macro listener 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#29)

``` rust
#[listener]
```

Mark an async function as an event listener.

Applications discover the tagged functions in their `app` library crate automatically. A package, or an application whose library has another name, opts in with [`Dispatcher::discover`](struct.Dispatcher.md#method.discover "method laravel::event::Dispatcher::discover").

The function’s first argument is an [`Event<T>`](struct.Event.md "struct laravel::event::Event"). Up to fifteen `Inject<T>` services and [`Section<T>`](../config/struct.Section.md "struct laravel::config::Section") config sections may follow it. The function returns `()` or `laravel::Result<()>`. The attribute rejects generic, unsafe, and non-async functions. `#[listener(at_dispatch)]` registers the function with [`Dispatcher::listen_at_dispatch`](struct.Dispatcher.md#method.listen_at_dispatch "method laravel::event::Dispatcher::listen_at_dispatch") instead of [`Dispatcher::listen`](struct.Dispatcher.md#method.listen "method laravel::event::Dispatcher::listen").

``` rust
use laravel::event::{Event, listener};

struct OrderPlaced;

#[listener]
async fn send_receipt(_: Event<OrderPlaced>) {}

#[listener(at_dispatch)]
async fn reserve_stock(_: Event<OrderPlaced>) {}
```

`#[listener(queued)]` makes a [`QueuedListener`](trait.QueuedListener.md "trait laravel::event::QueuedListener"). Dispatching the event pushes a [`Queued`](struct.Queued.md "struct laravel::event::Queued") job that holds the event, and a queue worker runs the listener later. The event must derive [`Queueable`](../queue/derive.Queueable.md "derive laravel::queue::Queueable"), so the queue stores the event’s model fields as their keys. [`Created<M>`](../model/struct.Created.md "struct laravel::model::Created") and [`Updated<M>`](../model/struct.Updated.md "struct laravel::model::Updated") are queueable too. [`Deleted<M>`](../model/struct.Deleted.md "struct laravel::model::Deleted") isn’t, because its row no longer exists.

After the event, a queued listener may take `Inject<T>` services, [`Section<T>`](../config/struct.Section.md "struct laravel::config::Section") config sections, and an [`&Attempt`](../queue/struct.Attempt.md "struct laravel::queue::Attempt"). The attribute turns the function into a unit struct with the function’s name, and [`Dispatcher::listen`](struct.Dispatcher.md#method.listen "method laravel::event::Dispatcher::listen") also accepts that struct. A queued listener takes the `name`, `queue`, `tries`, `max_errors`, `backoff`, `timeout`, `retry_for`, `debounce_for`, `max_wait`, and `fail_when_missing_models` options of [`#[job]`](../queue/attr.job.md "attr laravel::queue::job"), and these two options of its own:

| Option                 | Meaning                                                   |
|------------------------|-----------------------------------------------------------|
| `connection = "redis"` | The connection to push the job to, instead of the default |
| `delay = 10.minutes()` | How long the job waits before a worker may run it         |

``` rust
use laravel::event::{Event, listener};
use laravel::queue::Attempt;

#[derive(laravel::event::Event, laravel::queue::Queueable)]
pub struct OrderPlaced {
    pub order_id: i64,
}

#[listener(queued, queue = "emails", tries = 3, backoff = 1.minutes())]
async fn send_receipt(event: Event<OrderPlaced>, attempt: &Attempt) -> laravel::Result<()> {
    Ok(())
}
```

You may also place `#[listener(queued)]` on a struct’s `impl` block. The block defines an async `handle` function and may define optional `failed`, `should_queue`, `middleware`, and `debounce_id` functions. None of these functions take `self`. `handle` and `failed` take the `Event<T>` first, and the other functions take `&T`.

``` rust
use laravel::event::{Event, listener};

pub struct RewardGiftCard;

#[listener(queued)]
impl RewardGiftCard {
    fn should_queue(event: &OrderPlaced) -> bool {
        event.total >= 5000
    }

    async fn handle(event: Event<OrderPlaced>) -> laravel::Result<()> {
        Ok(())
    }

    async fn failed(event: Event<OrderPlaced>, error: &laravel::Error) {}
}
```

[ⓘ](attr.listener.md)

``` rust
#[laravel::event::listener]
fn invalid() {}
```

[ⓘ](attr.listener.md)

``` rust
struct NotSerializable;
#[laravel::event::listener(queued)]
async fn invalid(_: laravel::event::Event<NotSerializable>) {}
```

[ⓘ](attr.listener.md)

``` rust
#[laravel::event::listener]
async fn invalid(_: laravel::event::Event<String>) -> bool { false }
```
