> Laravel Rust 0.1.4 · `laravel::context::once` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.once.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/once.rs#53)

[laravel](../index.md)::[context](index.md)

# Function once 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/once.rs#53)

``` rust
pub fn once<F, Fut, T>(compute: F) -> impl Future<Output = T>where
    F: FnOnce() -> Fut + 'static,
    Fut: Future<Output = T> + Send + 'static,
    T: Clone + Send + Sync + 'static,
```

Computes a value once per [context](struct.Context.md "struct laravel::context::Context") and returns a clone of it.

Later calls from the same place in the same context get a clone of the first call’s result, including an `Err`. A request is one context, and so is each command, job, and call to `Application::scope`. To memoize a whole function, use the [`#[laravel::once]`](https://docs.rs/laravel-rust/0.1.4/laravel/context/macro@crate::once) attribute.

``` rust
/// The team's plan, fetched at most once per request.
pub async fn plan() -> laravel::Result<Option<Plan>> {
    laravel::once(|| async { Ok(laravel::resolve::<Billing>().await?.plan().await) }).await
}
```

Calls that run at the same time, such as Inertia props that resolve concurrently, share one computation. If one call stops waiting, such as when it times out, the computation keeps running for the other calls. Once every call has stopped waiting, Laravel drops the computation, and the next call starts it again. Return an `Arc` to avoid cloning large values.

The computation must be `Send` and own what it uses, because whichever call is waiting for it drives it.

The closure can’t capture variables. A captured variable wouldn’t be part of what identifies the result, so a closure that captures one doesn’t compile. The closure reads the context through helpers such as [`resolve`](../fn.resolve.md "fn laravel::resolve"). Pass any other input as the key of [`once_for`](../fn.once_for.md "fn laravel::once_for").

A value can’t depend on itself. If its closure computes the same value again, the closure waits forever.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application, such as in a task spawned without its [`Context`](struct.Context.md "struct laravel::context::Context"). If the computation panics, every call waiting for it panics with the same message, and the next call computes the value again.
