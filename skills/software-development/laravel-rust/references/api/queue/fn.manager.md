> Laravel Rust 0.1.4 · `laravel::queue::manager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.manager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#668)

[laravel](../index.md)::[queue](index.md)

# Function manager 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue.rs#668)

``` rust
pub fn manager() -> Inject<QueueManager>
```

Resolve the application’s queue manager from its context.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
