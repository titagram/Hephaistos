> Laravel Rust 0.1.4 · `laravel::foundation::ServiceProvider` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/trait.ServiceProvider.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#66)

[laravel](../index.md)::[foundation](index.md)

# Trait ServiceProvider 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#66)

``` rust
pub trait ServiceProvider:
    Send
    + Sync
    + 'static {
    // Provided methods
    fn config(&self, config: &mut Config, env: &Env) { ... }
    fn register(&self, app: &mut Registrar) { ... }
    fn boot(&self, app: &Container) -> impl Future<Output = Result<()>> + Send { ... }
}
```

Adds services, config, routes, and middleware to an application.

A service provider is a package’s entry point. An application needs no provider of its own, because its builder has callbacks for the same registrations, such as [`with_services`](struct.ApplicationBuilder.md#method.with_services "method laravel::foundation::ApplicationBuilder::with_services") and [`booted`](struct.ApplicationBuilder.md#method.booted "method laravel::foundation::ApplicationBuilder::booted"). Those callbacks run after every provider’s hooks.

Every method is optional. Each method runs for every provider, in the order the providers were added, after the framework’s internal providers. When the application is created:

1.  `config` sets the provider’s config defaults.
2.  The application’s config files replace the values they need.
3.  `register` declares services, routes, views, and other definitions with the final config, before the application’s registration callbacks run.

When the application boots, `boot` runs. Services are built the first time something resolves them.

``` rust
use laravel::config::{Config, Env};
use laravel::container::{Container, Inject, Registrar};
use laravel::foundation::ServiceProvider;

pub struct StripeConfig { key: String, webhooks: bool }
pub struct Stripe { key: String }

pub struct StripeServiceProvider;

impl ServiceProvider for StripeServiceProvider {
    fn config(&self, config: &mut Config, env: &Env) {
        config.set(StripeConfig {
            key: env.get("STRIPE_KEY").unwrap_or_default(),
            webhooks: env.get("STRIPE_WEBHOOKS").unwrap_or(true),
        });
    }

    fn register(&self, app: &mut Registrar) {
        app.singleton(|app| async move {
            Ok(Stripe { key: app.config().section::<StripeConfig>().key.clone() })
        });

        if app.config().section::<StripeConfig>().webhooks {
            app.routing().web(|route| {
                route.post("/stripe/webhook", webhook);
            });
        }
    }
}

async fn webhook(stripe: Inject<Stripe>) -> &'static str {
    "Received"
}
```

<a id="provided-methods"></a>

## Provided Methods

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#71)

#### `fn config(&self, config: &mut Config, env: &Env)`

Set the defaults of the provider’s config sections, usually read from the environment.

The application’s config files run after every provider’s `config` hook, so they can replace these defaults.

<a id="method.register"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#80)

#### `fn register(&self, app: &mut Registrar)`

Declare services and configure the application’s subsystem builders through [`Registrar`](../container/struct.Registrar.md "struct laravel::container::Registrar").

The configuration is final, but services aren’t built yet, so resolve dependencies in factories rather than in this hook. The application’s callbacks run after every provider’s `register` hook and can override its registrations.

<a id="method.boot"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/provider.rs#109)

#### `fn boot(&self, app: &Container) -> impl Future<Output = Result<()>> + Send`

Validate services and initialize integrations when the application boots.

The hook runs once every provider has registered. Resolving a service here builds the service if it isn’t built yet. Services are shared, so configure them in their factories rather than by mutating them here. The application’s `booted` callbacks run after every provider’s `boot` hook.

``` rust
use laravel::container::Container;
use laravel::foundation::ServiceProvider;

pub struct SearchServiceProvider;

impl ServiceProvider for SearchServiceProvider {
    async fn boot(&self, app: &Container) -> laravel::Result<()> {
        app.resolve::<Search>().await?.validate()
    }
}
```

<a id="errors"></a>

##### [§](#errors)Errors

An error stops the application from booting.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
