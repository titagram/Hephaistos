> Laravel Rust 0.1.4 · `laravel::container::resolve` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/container/fn.resolve.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#234)

[laravel](../index.md)::[container](index.md)

# Function resolve 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/container/mod.rs#234)

``` rust
pub fn resolve<T>() -> impl Future<Output = Result<Inject<T>, Error>> + Sendwhere
    T: Send + Sync + 'static + ?Sized,
```

Resolves a service from the container, from anywhere the application runs.

Handlers usually take an [`Inject`](struct.Inject.md "struct laravel::prelude::Inject") argument instead. Use `resolve` in code that has no such argument, such as a scheduled task or the closure given to [`once`](../fn.once.md "fn laravel::once").

``` rust
pub struct Billing;
impl Billing { async fn plan(&self) -> Option<Plan> { None } }

pub async fn plan() -> laravel::Result<Option<Plan>> {
    Ok(laravel::resolve::<Billing>().await?.plan().await)
}
```

The container builds a singleton on its first resolution and a transient service on every resolution.

<a id="errors"></a>

## [§](#errors)Errors

Fails when no service is registered as `T`, when its factory fails or panics, or when the service depends on itself, such as when its own factory resolves it.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application. See [`Context`](../context/struct.Context.md "struct laravel::context::Context").
