> Laravel Rust 0.1.4 · `laravel::container::singleton` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/container/attr.singleton.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#77)

[laravel](../index.md)::[container](index.md)

# Attribute Macro singleton 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#77)

``` rust
#[singleton]
```

Registers a singleton service: an async function as the factory of the service it returns, or a struct built from its fields. The container builds the service the first time something resolves it, and shares it from then on.

A function returns `laravel::Result<T>`, where `T` is the service. If it fails, the next resolution runs it again. The container resolves the function’s arguments as it builds the service: [`Inject<T>`](struct.Inject.md "struct laravel::container::Inject") and `Arc<T>` for other services, [`Section<T>`](../config/struct.Section.md "struct laravel::config::Section") for a config section, and a [`Container`](struct.Container.md "struct laravel::container::Container") for services the factory decides to resolve as it runs.

On a struct, the container resolves each field marked `#[inject]` as it resolves a function’s arguments. It starts every other field from its type’s [`Default`](https://doc.rust-lang.org/nightly/core/default/trait.Default.html "trait core::default::Default"), which suits state that the service changes as it’s used.

Applications discover these services in their `app` library crate, and packages opt in with \[`Registrar::discover`\]. Discovered services register after providers’ services and before the application’s `with_services` callbacks, so the application can still replace them. Declare the module that holds the service with `mod`. Otherwise, Rust doesn’t compile the module, and the application doesn’t discover the service.

`#[singleton(as = dyn Trait)]` also registers the service under a trait contract, as the same instance. Repeat `as = ..` for several contracts. For a service built anew on every resolution, use [`#[bind]`](attr.bind.md "attr laravel::container::bind").

``` rust
use laravel::config::Section;
use laravel::container::{Inject, singleton};

pub struct StripeConfig { key: String }
pub struct HttpClient;
pub struct Stripe { key: String }

pub trait Billing: Send + Sync {}
impl Billing for Stripe {}

#[singleton(as = dyn Billing)]
async fn stripe(config: Section<StripeConfig>, http: Inject<HttpClient>) -> laravel::Result<Stripe> {
    Ok(Stripe { key: config.key.clone() })
}
```

``` rust
use std::sync::Arc;
use std::sync::atomic::AtomicU64;
use laravel::container::singleton;

pub struct Inventory;
pub struct Stripe;

#[singleton]
pub struct Checkout {
    #[inject]
    inventory: Arc<Inventory>,
    #[inject]
    stripe: Arc<Stripe>,
    orders: AtomicU64,
}
```

[ⓘ](attr.singleton.md)

``` rust
#[laravel::container::singleton]
async fn invalid(number: u32) -> laravel::Result<String> { Ok(number.to_string()) }
```
