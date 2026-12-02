> Laravel Rust 0.1.4 · `laravel::container` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/container/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/mod.rs#1)

[laravel](../index.md)

# Module container 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/mod.rs#1)

The service container, which builds the application’s services and shares them with the code that needs them.

Your application holds long-lived values, such as API clients and connection pools, that handlers shouldn’t build on every request. Register each one once, and the container builds it the first time something asks for it:

- Put [`#[singleton]`](attr.singleton.md "attr laravel::container::singleton") or [`#[bind]`](attr.bind.md "attr laravel::container::bind") on an async function, which becomes the factory of the service it returns, or on a struct, which the container builds from its `#[inject]` fields. The application discovers both without any registration.
- Call [`instance`](struct.Registrar.md#method.instance "method laravel::container::Registrar::instance"), [`singleton`](struct.Registrar.md#method.singleton "method laravel::container::Registrar::singleton"), or [`bind`](struct.Registrar.md#method.bind "method laravel::container::Registrar::bind") on the [`Registrar`](struct.Registrar.md "struct laravel::container::Registrar") that a service provider or `with_services` callback receives.
- To use a service, a handler takes an [`Inject`](struct.Inject.md "struct laravel::prelude::Inject") argument. Other code calls [`resolve`](../fn.resolve.md "fn laravel::resolve"), and factories and boot hooks resolve services through the [`Container`](struct.Container.md "struct laravel::container::Container") they receive.

The container builds a singleton once and shares it, and builds a transient service on every resolution. A resolution fails when the service isn’t registered, when it depends on itself, or when its factory fails. After a failure, the next resolution builds the service again.

A factory may spawn a task with [`task::spawn`](../task/fn.spawn.md "fn laravel::task::spawn"). If that task resolves the factory’s own service before the factory returns, the resolution fails with the same error as a service that depends on itself, because the factory may be waiting for the task.

``` rust
use laravel::config::Section;
use laravel::container::{Inject, singleton};

#[derive(Clone, Section)]
pub struct StripeConfig {
    #[env("STRIPE_KEY", required)]
    pub key: String,
}

pub struct Stripe {
    key: String,
}

impl Stripe {
    pub async fn charge(&self, cents: u64) -> laravel::Result<()> {
        // ...
        Ok(())
    }
}

#[singleton]
async fn stripe(config: Section<StripeConfig>) -> laravel::Result<Stripe> {
    Ok(Stripe { key: config.key.clone() })
}

pub async fn store(stripe: Inject<Stripe>) -> laravel::Result<&'static str> {
    stripe.charge(2_000).await?;

    Ok("Paid")
}
```

See the [service container guide](../../manual/container.md).

<a id="structs"></a>

## Structs

[Container](struct.Container.md)  
A handle to the application’s services, for resolving them.

[Inject](struct.Inject.md)  
A service from the container, as a handler or middleware argument.

[Registrar](struct.Registrar.md)  
Registers services and subsystem definitions, such as routes, commands, and drivers.

<a id="traits"></a>

## Traits

[Callback](trait.Callback.md)  
An async function or closure whose arguments the container resolves when it’s called.

[CallbackResult](trait.CallbackResult.md)  
The return type of a callback that runs for its effect: `()` or `laravel::Result<()>`.

<a id="functions"></a>

## Functions

[resolve](fn.resolve.md)  
Resolves a service from the container, from anywhere the application runs.

<a id="attributes"></a>

## Attribute Macros

[bind](attr.bind.md)  
Registers a transient service, built anew on every resolution: an async function as its factory, or a struct built from its fields.

[singleton](attr.singleton.md)  
Registers a singleton service: an async function as the factory of the service it returns, or a struct built from its fields. The container builds the service the first time something resolves it, and shares it from then on.
