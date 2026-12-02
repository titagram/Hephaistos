> Laravel Rust 0.1.4 · `laravel::container::Registrar` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/container/struct.Registrar.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#66)

[laravel](../index.md)::[container](index.md)

# Struct Registrar 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#66)

``` rust
pub struct Registrar { /* private fields */ }
```

Registers services and subsystem definitions, such as routes, commands, and drivers.

A provider receives a `Registrar` in [`ServiceProvider::register`](../foundation/trait.ServiceProvider.md#method.register "method laravel::foundation::ServiceProvider::register"), and so does a callback given to [`with_services`](../foundation/struct.ApplicationBuilder.md#method.with_services "method laravel::foundation::ApplicationBuilder::with_services"). Registering a type again replaces its earlier registration. The configuration is final by the time the registrar runs, so you can decide which services to register, or which implementation to build:

``` rust
use std::sync::Arc;
use laravel::container::Registrar;

fn register(app: &mut Registrar) {
    if app.config().section::<TelescopeConfig>().enabled {
        app.instance(Telescope);
    }

    app.singleton(|app| async move {
        Database::connect(&app.config().section::<DatabaseConfig>().url).await
    });

    app.singleton(|app| async move {
        let database = app.resolve::<Database>().await?;

        Ok(Orders::new(database))
    });
}
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Registrar"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#98)

### `impl Registrar`

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#147)

#### `pub fn config(&self) -> &Config`

Returns the application’s final configuration, after every config file has run.

<a id="method.events"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#153)

#### `pub const fn events(&mut self) -> &mut Dispatcher`

Returns the event dispatcher, to register listeners. These listeners register before the application’s discovered listeners and its `with_events` callbacks.

<a id="method.sessions"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#159)

#### `pub const fn sessions(&mut self) -> &mut Drivers`

Returns the session drivers, to register a named session factory. Only the configured driver’s factory runs, when a request first uses the session.

<a id="method.features"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#165)

#### `pub const fn features(&mut self) -> &mut Drivers`

Returns the feature store drivers, to register a named driver. Only the configured driver’s factory runs, when the application boots.

<a id="method.cache"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#183)

#### `pub const fn cache(&mut self) -> &mut Drivers`

Returns the cache drivers, to register a named driver. The driver’s factory creates each store that uses the driver when the store is first used.

``` rust
use laravel::{cache::MemoryStore, container::Registrar, foundation::ServiceProvider};

struct Package;

impl ServiceProvider for Package {
    fn register(&self, app: &mut Registrar) {
        app.cache().extend("package", |_app, _definition| async { Ok(MemoryStore::default()) });
    }
}
```

<a id="method.search"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#212)

#### `pub const fn search(&mut self) -> &mut Drivers`

Returns the search engine drivers, to register a named engine. `SEARCH_ENGINE` set to the driver’s name chooses it, and its factory creates the engine on the first search or sync.

``` rust
use laravel::{container::Registrar, foundation::ServiceProvider};

struct Package;

impl ServiceProvider for Package {
    fn register(&self, app: &mut Registrar) {
        app.search().extend("algolia", |_app, _definition| async { Ok(Algolia) });
    }
}
```

<a id="method.workflow"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#256)

#### `pub const fn workflow(&mut self) -> &mut Drivers`

Returns the workflow store drivers, to register a named store that keeps workflow runs. The driver’s factory creates the store when a run first needs it.

``` rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;

struct DynamoWorkflows;

impl ServiceProvider for DynamoWorkflows {
    fn register(&self, app: &mut Registrar) {
        app.workflow().extend("dynamodb", |_app, _definition| async { Ok(DynamoStore::default()) });
    }
}
```

<a id="method.mail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#284)

#### `pub const fn mail(&mut self) -> &mut Drivers`

Returns the mail drivers, to register a named transport. The driver’s factory creates the transport of each mailer that uses the driver on the mailer’s first send.

``` rust
use laravel::container::Registrar;
use laravel::foundation::ServiceProvider;
use laravel::mail::{Email, SentMessage, Transport};

struct Postmark;

impl Transport for Postmark {
    async fn send(&self, _email: &Email) -> laravel::Result<SentMessage> {
        Ok(SentMessage::default())
    }
}

struct PostmarkProvider;

impl ServiceProvider for PostmarkProvider {
    fn register(&self, app: &mut Registrar) {
        app.mail().extend("postmark", |_app, _definition| async { Ok(Postmark) });
    }
}
```

<a id="method.social"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#316)

#### `pub const fn social(&mut self) -> &mut Drivers`

Returns the social login providers, to register a provider under a name, such as `gitlab`. Each provider’s factory runs once, while the application starts. See [`Driver`](../auth/social/trait.Driver.md "trait laravel::auth::social::Driver") for writing a provider.

``` rust
use laravel::auth::social::{self, Driver, Profile, Tokens};
use laravel::{container::Registrar, foundation::ServiceProvider};

struct GitLab;

impl Driver for GitLab {
    fn authorize_url(&self) -> String { "https://gitlab.com/oauth/authorize".into() }
    fn token_url(&self) -> String { "https://gitlab.com/oauth/token".into() }
    fn scopes(&self) -> &[&str] { &["openid", "profile", "email"] }

    async fn user(&self, tokens: &Tokens<'_>) -> Result<Profile, social::Error> {
        tokens.user_info("https://gitlab.com/oauth/userinfo").await
    }
}

struct GitLabProvider;

impl ServiceProvider for GitLabProvider {
    fn register(&self, app: &mut Registrar) {
        app.social().extend("gitlab", |_config| GitLab);
    }
}
```

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#323)

#### `pub const fn queue(&mut self) -> &mut Drivers`

Returns the queue drivers, to register a named driver. The driver’s factory creates the driver of each connection that uses it, when a job is first pushed to the connection or a worker first works it. See [`Drivers`](../queue/struct.Drivers.md "struct laravel::queue::Drivers") for writing a driver.

<a id="method.routing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#329)

#### `pub const fn routing(&mut self) -> &mut Routing`

Returns the routing definition, to register routes and package assets. These register before the application’s routing callbacks.

<a id="method.middleware"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#335)

#### `pub const fn middleware(&mut self) -> &mut MiddlewareConfig`

Returns the middleware configuration. Changes made here apply before the application’s middleware callbacks.

<a id="method.views"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#341)

#### `pub const fn views(&mut self) -> &mut ViewConfig`

Returns the view configuration, to register view engines, namespaces, and shared data. These register before the application’s view callbacks.

<a id="method.logging"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#347)

#### `pub const fn logging(&mut self) -> &mut LogLayers`

Returns the log layers, to register `tracing` layers. These register before the application’s logging callbacks.

<a id="method.errors"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#353)

#### `pub const fn errors(&mut self) -> &mut Errors`

Returns the error configuration, to register how errors are reported and rendered. These register before the application’s error callbacks.

<a id="method.head"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#359)

#### `pub const fn head(&mut self) -> &mut HeadConfig`

Returns the head configuration, to set head defaults and error page metadata. The application’s head callbacks run later, so their settings win.

<a id="method.commands"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#386)

#### `pub const fn commands(&mut self) -> &mut Commands`

Returns the console commands, to register commands. These register before the application’s command callbacks.

``` rust
use laravel::{console::clap, container::Registrar, foundation::ServiceProvider};

#[derive(clap::Parser)]
#[command(name = "package:run")]
struct Run;

#[laravel::console::command]
impl Run {
    async fn handle(self) {}
}

struct Package;

impl ServiceProvider for Package {
    fn register(&self, app: &mut Registrar) {
        app.commands().add::<Run>();
    }
}
```

<a id="method.schedule"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#404)

#### `pub const fn schedule(&mut self) -> &mut Schedule`

Returns the schedule, to add scheduled tasks. These come before the application’s schedule callbacks.

``` rust
use laravel::{container::Registrar, foundation::ServiceProvider};

struct Package;

impl ServiceProvider for Package {
    fn register(&self, app: &mut Registrar) {
        app.schedule().call(|| async {}).name("package:prune").daily();
    }
}
```

<a id="method.ticks"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#423)

#### `pub const fn ticks(&mut self) -> &mut Ticks`

Returns the ticks, to add work that repeats in the server and queue workers. These come before the application’s ticks.

``` rust
use laravel::time::ToSpan;
use laravel::{container::Registrar, foundation::ServiceProvider};

struct Package;

impl ServiceProvider for Package {
    fn register(&self, app: &mut Registrar) {
        app.ticks().every(30.seconds(), || async {}).name("package:refresh");
    }
}
```

<a id="method.migrations"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#437)

#### `pub const fn migrations(&mut self) -> &mut Migrations`

Returns the migrations, to register a package’s migrations. They run with the application’s migrations, in name order. Build them with [`migrations!`](../db/macro.migrations.md "macro laravel::db::migrations"), which embeds them in the binary:

[ⓘ](struct.Registrar.md)

``` rust
fn register(&self, app: &mut Registrar) {
    app.migrations().add(laravel::db::migrations!("database/migrations"));
}
```

<a id="method.instance"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#452)

#### `pub fn instance<T: Send + Sync + 'static>(&mut self, service: T) -> &mut Self`

Registers a service that’s already built. Everything that resolves `T` shares it.

``` rust
use laravel::container::Registrar;

fn register(app: &mut Registrar) {
    app.instance(Stripe::new("sk_test_..."));
}
```

<a id="method.instance_as"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#487)

#### `pub fn instance_as<T: ?Sized + Send + Sync + 'static>( &mut self, service: Arc<T>, ) -> &mut Self`

Registers a shared service that’s already built under `T`, which may be a trait object.

The service registers as `T`, not `Arc<T>`, so code resolves `T` or takes `Inject<T>`.

``` rust
use std::sync::Arc;
use laravel::{Application, config::Env};

trait Greeting: Send + Sync {
    fn text(&self) -> &str;
}

struct Hello;

impl Greeting for Hello {
    fn text(&self) -> &str {
        "Hello"
    }
}

let app = Application::configure()
    .replace_env(Env::default())
    .with_services(|app| {
        app.instance_as(Arc::new(Hello) as Arc<dyn Greeting>);
    })
    .create();

laravel::testing::__run(async {
    assert_eq!(app.resolve::<dyn Greeting>().await.text(), "Hello");
});
```

<a id="method.bind"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#519)

#### `pub fn bind<T, F, Fut>(&mut self, factory: F) -> &mut Self`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](struct.Container.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<T\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Registers a transient service, which an async factory builds anew on every resolution.

Each resolution runs the factory, even when several run at the same time. The factory runs in the context that resolves the service, so in a request it sees the request’s [context values](../context/index.md "mod laravel::context") and URL. A singleton that depends on a transient service keeps the instance it received when it was built.

``` rust
use std::sync::Arc;
use laravel::{Application, config::Env};

struct Report;

let app = Application::configure()
    .replace_env(Env::default())
    .with_services(|services| {
        services.bind(|_| async { Ok(Report) });
    })
    .create();

laravel::testing::__run(async {
    let first: Arc<Report> = app.resolve::<Report>().await.into();
    let second: Arc<Report> = app.resolve::<Report>().await.into();

    assert!(!Arc::ptr_eq(&first, &second));
});
```

<a id="method.bind_as"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#548)

#### `pub fn bind_as<T, F, Fut>(&mut self, factory: F) -> &mut Self`

where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](struct.Container.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<[Arc](https://doc.rust-lang.org/nightly/alloc/rcs/arc/struct.Arc.html)\<T\>\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Registers a transient service under `T`, which may be a trait object, built by a factory that returns `Arc<T>`.

The factory runs on every resolution. It may return an existing handle to share it instead of building a new instance.

``` rust
use std::sync::Arc;
use laravel::container::Registrar;

trait Reports: Send + Sync {}

struct Report;

impl Reports for Report {}

fn register(app: &mut Registrar) {
    app.bind_as(|_| async { Ok(Arc::new(Report) as Arc<dyn Reports>) });
}
```

<a id="method.singleton"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#580)

#### `pub fn singleton<T, F, Fut>(&mut self, factory: F) -> &mut Self`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](struct.Container.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<T\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Registers a singleton, which an async factory builds the first time it’s resolved, then shares.

The factory resolves the services it depends on from the [`Container`](struct.Container.md "struct laravel::container::Container") it receives, in whatever order they were registered. It runs in a context of its own, not in the request that first resolves the service. If the factory fails, the next resolution runs it again. A later registration of the same type, such as the application’s own, replaces a package’s service.

``` rust
use laravel::container::Registrar;

fn register(app: &mut Registrar) {
    app.singleton(async |app| {
        let key = &app.config().section::<StripeConfig>().key;

        Ok(Stripe::new(key))
    });
}
```

<a id="method.singleton_as"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#629)

#### `pub fn singleton_as<T, F, Fut>(&mut self, factory: F) -> &mut Self`

where T: ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, F: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)([Container](struct.Container.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<[Arc](https://doc.rust-lang.org/nightly/alloc/rcs/arc/struct.Arc.html)\<T\>\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Registers a singleton under `T`, which may be a trait object, built by a factory that returns `Arc<T>`.

The factory may resolve a concrete singleton and return its handle as a trait object, so both share one instance. A trait object must be `Send + Sync + 'static`.

``` rust
use std::sync::Arc;
use laravel::testing::MakesHttpRequests;
use laravel::{Application, config::Env, container::Inject};

trait Greeting: Send + Sync {
    fn text(&self) -> &str;
}

struct Hello;

impl Greeting for Hello {
    fn text(&self) -> &str {
        "Hello"
    }
}

let app = Application::configure()
    .replace_env(Env::default())
    .with_services(|app| {
        app.singleton(|_| async { Ok(Hello) });
        app.singleton_as(|app| async move { Ok(app.resolve::<Hello>().await? as Arc<dyn Greeting>) });
    })
    .with_routing(|routing, _| {
        routing.routes(|route| {
            route.get("/", |greeting: Inject<dyn Greeting>| async move { greeting.text().to_owned() });
        });
    })
    .create();

laravel::testing::__run(async {
    app.get("/").await.assert_see("Hello");
});
```

<a id="method.discover"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#675)

#### `pub fn discover(&mut self, crate_name: &str) -> &mut Self`

Discovers and registers a crate’s [`#[singleton]`](attr.singleton.md "attr laravel::container::singleton") and [`#[bind]`](attr.bind.md "attr laravel::container::bind") services, [`#[listener]`](../event/attr.listener.md "attr laravel::event::listener") functions, [command functions](../console/attr.command.md "attr laravel::console::command"), and [`#[schedule::tasks]`](../schedule/attr.tasks.md "attr laravel::schedule::tasks") functions.

It leaves out the crate’s [`#[seeder]`](../db/attr.seeder.md "attr laravel::db::seeder") functions. Only the application discovers seeders, with [`with_seeders`](../foundation/struct.ApplicationBuilder.md#method.with_seeders "method laravel::foundation::ApplicationBuilder::with_seeders").

Applications discover the `app` crate automatically. They register its services after providers register theirs and before `with_services` callbacks, and register its listeners as [`Dispatcher::discover`](../event/struct.Dispatcher.md#method.discover "method laravel::event::Dispatcher::discover") describes. To opt in another crate, pass `env!("CARGO_CRATE_NAME")` from a package’s provider, or from an application with a custom library name. Discovering a crate again does nothing. If two of a crate’s services register under the same type, the application doesn’t start, and the startup error names both.

``` rust
use laravel::{container::Registrar, foundation::ServiceProvider};

struct BillingServiceProvider;

impl ServiceProvider for BillingServiceProvider {
    fn register(&self, app: &mut Registrar) {
        app.discover(env!("CARGO_CRATE_NAME"));
    }
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Registrar"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#728)

### `impl Debug for Registrar`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/container/registrar.rs#729)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
