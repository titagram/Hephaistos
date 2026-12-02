> Laravel Rust 0.1.4 · `laravel::foundation::ApplicationBuilder` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/struct.ApplicationBuilder.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#354)

[laravel](../index.md)::[foundation](index.md)

# Struct ApplicationBuilder 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#354)

``` rust
pub struct ApplicationBuilder { /* private fields */ }
```

Configures an [`Application`](struct.Application.md "struct laravel::foundation::Application").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-ApplicationBuilder"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#367)

### `impl ApplicationBuilder`

<a id="method.replace_env"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#373)

#### `pub fn replace_env(self, env: Env) -> Self`

Read configuration from this environment alone, instead of the process’s environment and `.env`.

Use this in tests that need full control over the variables. To add variables instead, use [`with_env`](#method.with_env "method laravel::foundation::ApplicationBuilder::with_env") or [`with_envs`](#method.with_envs "method laravel::foundation::ApplicationBuilder::with_envs").

<a id="method.for_testing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#420)

#### `pub fn for_testing(self, base_path: impl AsRef<Path>) -> Self`

Configure the application for tests.

Reads `.env.testing` in `base_path` when present, or `.env` in `base_path` otherwise, with process environment variables taking precedence over the file. Sets `APP_ENV` to `testing` and `APP_BASE_PATH` to `base_path`, and fills in fast, in-memory fallbacks for any of the variables below that aren’t already set (including a generated `APP_KEY` when `APP_KEY` is unset or empty).

``` rust
use laravel::config::app::Environment;

let app = laravel::Application::configure()
    .for_testing(env!("CARGO_MANIFEST_DIR"))
    .with_envs([("APP_NAME", "Bookings")])
    .create();

assert!(matches!(app.config().app.env, Environment::Testing));
assert_eq!(app.config().app.name, "Bookings");
```

| Variable               | Fallback when unset            |
|------------------------|--------------------------------|
| `APP_DEBUG`            | `true`                         |
| `APP_KEY`              | A new key for each application |
| `BCRYPT_ROUNDS`        | `4`                            |
| `BROADCAST_CONNECTION` | `discard`                      |
| `CACHE_STORE`          | `memory`                       |
| `FEATURE_STORE`        | `memory`                       |
| `INERTIA_SSR`          | `false`                        |
| `MAIL_MAILER`          | `log`                          |
| `OTEL_SDK_DISABLED`    | `true`                         |
| `QUEUE_CONNECTION`     | `sync`                         |
| `SESSION_DRIVER`       | `memory`                       |
| `SMS_SENDER`           | `log`                          |
| `WORKFLOW_STORE`       | `memory`                       |

Because those entries are fallbacks, values set in `.env` or `.env.testing` take effect unless overridden with [`with_env`](#method.with_env "method laravel::foundation::ApplicationBuilder::with_env") or [`with_envs`](#method.with_envs "method laravel::foundation::ApplicationBuilder::with_envs") (for example, in `src/testing.rs`).

The `testing` environment also sends every queued job to the default connection, even a job that names its own, so queued work runs during the test.

<a id="method.with_env"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#460)

#### `pub fn with_env(self, key: impl Into<String>, value: impl Into<String>) -> Self`

Set an environment variable on top of the variables the application reads.

The value replaces any variable with the same name, as [`with_envs`](#method.with_envs "method laravel::foundation::ApplicationBuilder::with_envs") does:

``` rust
let app = laravel::Application::configure()
    .for_testing(env!("CARGO_MANIFEST_DIR"))
    .with_env("APP_NAME", "Bookings")
    .create();

assert_eq!(app.config().app.name, "Bookings");
```

<a id="method.with_envs"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#481)

#### `pub fn with_envs<K: Into<String>, V: Into<String>>( self, vars: impl IntoIterator<Item = (K, V)>, ) -> Self`

Set environment variables on top of the variables the application reads.

Each value replaces any variable with the same name. The values apply to whichever environment the application reads, whether that’s the one from [`for_testing`](#method.for_testing "method laravel::foundation::ApplicationBuilder::for_testing"), the one from [`replace_env`](#method.replace_env "method laravel::foundation::ApplicationBuilder::replace_env"), or the process’s environment and `.env`. The order of the calls doesn’t matter:

``` rust
use laravel::config::Env;

let app = laravel::Application::configure()
    .with_envs([("APP_DEBUG", "true")])
    .replace_env(Env::from_iter([("APP_DEBUG", "false")]))
    .create();

assert!(app.config().app.debug);
```

<a id="method.with_config"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#492)

#### `pub fn with_config( self, configure: impl FnOnce(&mut Config, &Env) + 'static, ) -> Self`

Adjust the configuration read from the environment.

The callbacks run after every service provider has set its config defaults and after the application’s [`#[config::section]`](../config/attr.section.md "attr laravel::config::section") functions, so they can replace both. They run before providers register services.

<a id="method.with_providers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#500)

#### `pub fn with_providers(self, configure: impl FnOnce(&mut Providers)) -> Self`

Add service providers, from packages or the application itself.

The providers run in the order you add them, after the framework’s internal providers.

<a id="method.with_services"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#524)

#### `pub fn with_services( self, register: impl FnOnce(&mut Registrar) + 'static, ) -> Self`

Register the application’s services, as a provider’s `register` hook does.

The callback runs after every service provider has registered its services, and after Laravel discovers the `app` crate’s [`#[singleton]`](../container/attr.singleton.md "attr laravel::container::singleton") and [`#[bind]`](../container/attr.bind.md "attr laravel::container::bind") services. Registering one of those types again replaces it. Register drivers here too, such as [cache drivers](../cache/struct.Drivers.md "struct laravel::cache::Drivers") with `app.cache().extend(..)`.

``` rust
use laravel::Application;

Application::configure()
    .with_services(|app| {
        app.instance(Clock::system());
    })
```

<a id="method.with_events"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#539)

#### `pub fn with_events( self, configure: impl FnOnce(&mut Dispatcher, &Config) + 'static, ) -> Self`

Register event listeners with the final configuration.

The callback runs after every provider’s registrations and after Laravel discovers the tagged listeners in the `app` crate. Listeners run in the order they’re registered.

``` rust
use laravel::{Application, event::Event};
struct OrderPlaced;
async fn record(_: Event<OrderPlaced>) {}
Application::configure().with_events(|events, _| { events.listen(record); });
```

<a id="method.with_auth"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#567)

#### `pub fn with_auth( self, configure: impl FnOnce(&mut AuthConfig, &Config) + 'static, ) -> Self`

Register the application’s [session guard](../auth/struct.AuthConfig.md "struct laravel::auth::AuthConfig"), which logs users in and out.

``` rust
laravel::Application::configure().with_auth(|auth, _| {
    auth.session::<Users>();
});
```

<a id="method.booted"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#592)

#### `pub fn booted<F, Fut, R>(self, booted: F) -> Self`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)([Container](../container/struct.Container.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = R\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, R: [CallbackResult](../container/trait.CallbackResult.md) + 'static,

Validate shared services and initialize integrations when the application boots.

The callbacks run once, in registration order, after every provider’s `boot` hook. Resolving a service in a callback builds the service if it isn’t built yet, so configure services in their factories rather than here.

A callback’s future returns nothing, or a [`laravel::Result`](../type.Result.md "type laravel::Result") when it can fail. An error stops the application from booting.

``` rust
use laravel::Application;

Application::configure()
    .booted(|app| async move {
        app.resolve::<Search>().await?.validate()?;
        Ok(())
    })
```

<a id="method.with_routing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#607)

#### `pub fn with_routing( self, configure: impl FnOnce(&mut Routing, &Config) + 'static, ) -> Self`

Register the route files and the health check.

The callback runs after every service provider has added its routes. It receives the final configuration, so it can decide which routes to add.

<a id="method.with_middleware"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#637)

#### `pub fn with_middleware( self, configure: impl FnOnce(&mut MiddlewareConfig, &Config) + 'static, ) -> Self`

Configure global middleware and the `web` and `api` groups.

The callback runs after every service provider has added its middleware, so it can remove middleware a provider added. It receives the final configuration, so it can decide which middleware to add.

``` rust
use laravel::Application;

Application::configure()
    .with_middleware(|middleware, config| {
        if config.app.debug {
            middleware.web(|web| {
                web.append(Debugbar);
            });
        }
    })
```

<a id="method.with_logging"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#645)

#### `pub fn with_logging( self, configure: impl FnOnce(&mut LogLayers, &Config) + 'static, ) -> Self`

Send log events to any `tracing` layer, such as Sentry’s, alongside the configured channels.

The callback runs after every service provider has added its own layers, and it receives the final configuration.

<a id="method.with_views"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#652)

#### `pub fn with_views( self, configure: impl FnOnce(&mut ViewConfig, &Config) + 'static, ) -> Self`

Configure views, including template engines, namespaces, and data shared with every view.

The callback runs after every service provider’s registrations.

<a id="method.with_errors"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#660)

#### `pub fn with_errors( self, configure: impl FnOnce(&mut Errors, &Config) + 'static, ) -> Self`

Configure how errors are reported and rendered.

The callback runs after every service provider’s registrations and receives the final configuration. The statuses and renderers it sets replace a package’s.

<a id="method.with_head"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#683)

#### `pub fn with_head( self, configure: impl FnOnce(&mut HeadConfig, &Config) + 'static, ) -> Self`

Configure the document head, with defaults for every page and metadata for error pages.

The callback runs after every service provider’s registrations and receives the final configuration, so its settings win over a package’s.

``` rust
use laravel::Application;
use laravel::head::{Head, Robots};

Application::configure()
    .with_head(|head, config| {
        let name = &config.app.name;

        head.defaults(Head::new().title(name).title_template(format!("%s · {name}")).canonical());
        head.errors(Head::new().robots([Robots::NoIndex, Robots::Follow]));
        head.error(404, Head::new().description("The page you are looking for could not be found."));
    })
```

<a id="method.with_commands"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#691)

#### `pub fn with_commands( self, configure: impl FnOnce(&mut Commands, &Config) + 'static, ) -> Self`

Register console commands with the final configuration.

The callback runs after every service provider’s [`register`](trait.ServiceProvider.md#method.register "method laravel::foundation::ServiceProvider::register") hook, so the application’s commands replace package commands with the same name.

<a id="method.with_seeders"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#706)

#### `pub fn with_seeders( self, configure: impl FnOnce(&mut Seeders, &Config) + 'static, ) -> Self`

Add seeders that `db:seed` can run by name, with the final configuration.

Applications usually discover the seeders in their `app` crate. Package providers can’t add seeders.

``` rust
laravel::Application::configure().with_seeders(|seeders, _| {
    seeders.discover(env!("CARGO_CRATE_NAME"));
});
```

<a id="method.with_schedule"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#721)

#### `pub fn with_schedule( self, configure: impl FnOnce(&mut Schedule, &Config) + 'static, ) -> Self`

Add scheduled tasks with the final configuration.

The tasks come after every provider’s tasks and the tasks from the application’s [`#[schedule::tasks]`](../schedule/attr.tasks.md "attr laravel::schedule::tasks") function. The `schedule:run` command runs due tasks concurrently, unless they’re marked [`blocking`](../schedule/struct.Task.md#method.blocking "method laravel::schedule::Task::blocking").

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async {}).name("prune").daily();
});
```

<a id="method.with_ticks"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#737)

#### `pub fn with_ticks( self, configure: impl FnOnce(&mut Ticks, &Config) + 'static, ) -> Self`

Add ticks, which repeat in the server and in queue workers.

The callback runs after every provider has added its ticks, and it receives the final configuration.

``` rust
use laravel::time::ToSpan;

laravel::Application::configure().with_ticks(|ticks, _| {
    ticks.every(30.seconds(), || async {}).name("refresh-flags").immediately();
});
```

<a id="method.with_migrations"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#749)

#### `pub fn with_migrations(self, migrations: Migrations) -> Self`

Register the application’s migrations.

The `migrate` commands run these migrations and every package’s migrations, in name order.

[ⓘ](struct.ApplicationBuilder.md)

``` rust
laravel::Application::configure().with_migrations(laravel::db::migrations!("database/migrations"));
```

<a id="method.with_schema"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#768)

#### `pub fn with_schema(self, dumps: SchemaDumps) -> Self`

Register the application’s schema dumps, which `schema:dump` writes.

When no migration has run on a connection’s database, `migrate`, `migrate:fresh`, and [`refresh_database`](#method.refresh_database "method laravel::foundation::ApplicationBuilder::refresh_database") load the connection’s dump first, then run the migrations that are still pending. Without an embedded dump, they read the connection’s dump from `database/schema` on disk.

[ⓘ](struct.ApplicationBuilder.md)

``` rust
laravel::Application::configure()
    .with_migrations(laravel::db::migrations!("database/migrations"))
    .with_schema(laravel::db::schema!("database/schema"));
```

<a id="method.refresh_database"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#827)

#### `pub fn refresh_database(self) -> Self`

Give each test a database of its own, built by the migrations, and roll back what the test changed.

Call this on a test application, which runs with `APP_ENV=testing`:

``` rust
use laravel::foundation::ApplicationBuilder;

pub fn configure() -> ApplicationBuilder {
    laravel::Application::configure()
        .for_testing(env!("CARGO_MANIFEST_DIR"))
        .with_env("DATABASE_URL", "postgres://postgres@127.0.0.1/laravel_test")
        .refresh_database()
}
```

When the application boots, it borrows a numbered copy of the default connection’s database, such as `laravel_test_1`, that no other running test uses. Laravel creates the copy if it doesn’t exist. Laravel rebuilds the copy, as `migrate:fresh` does, when the application has recompiled since the copy was built or when a previous test committed to it. Each connection runs the test on one physical connection, inside a transaction that’s never committed. The application’s own transactions become savepoints in that transaction, and `db::after_commit` callbacks run when the savepoints commit. An in-memory SQLite database starts empty, so each test migrates its own.

Lock files in the temporary directory mark the copies in use, so tests in other threads and processes borrow other copies, under both `cargo test` and `cargo nextest`. Each [`migrations!`](../db/macro.migrations.md "macro laravel::db::migrations") call records a number that changes each time its crate compiles. Any change to the application’s code or to a dependency therefore rebuilds the copies on the next run, but editing only the tests doesn’t. To rebuild the copies anyway, such as after you change a file that a migration reads, touch a source file such as `src/app.rs`.

Inside the transaction:

- A query waits for the connection while another query or a transaction holds it, such as in a spawned task, and fails after 5 seconds.
- Other processes, such as a queue worker started separately, don’t see the test’s rows.
- Only the default connection gets a copy of its own. Other connections run in a transaction on the database they’re configured with, which isn’t migrated, and tests running at the same time share it.
- A handle from `outside_transaction()` runs apart from the test’s transaction. On PostgreSQL and MySQL it uses a second connection to the test’s database, which doesn’t see the test’s rows. On SQLite it uses the test’s connection, so its writes roll back with the test.
- Auto-increment IDs keep counting between tests on PostgreSQL and MySQL.
- If a query is canceled before the database answers, such as by a timeout, Laravel discards the connection and what the test wrote, and later queries start a new transaction.
- On MySQL, a DDL statement such as `CREATE TABLE` commits the transaction. Later statements then commit as they run, and the application’s transactions fail. Laravel rebuilds the copy before the next test uses it.

<a id="method.seed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#854)

#### `pub fn seed<S, F>(self, seeder: S) -> Self`

where S: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run a seeder in each test’s transaction when the application boots.

Call this together with [`refresh_database`](#method.refresh_database "method laravel::foundation::ApplicationBuilder::refresh_database") on a test application:

``` rust
fn app_with_roles() -> Application {
    configure().seed(roles).create()
}
```

The seeder’s rows roll back with the rest of the test. Any `async fn` that returns [`laravel::Result<()>`](../type.Result.md "type laravel::Result") works as a seeder. A [`#[seeder]`](../db/attr.seeder.md "attr laravel::db::seeder") that the database’s [`seed_once`](#method.seed_once "method laravel::foundation::ApplicationBuilder::seed_once") seeder already ran doesn’t run again. Without `refresh_database`, the application fails to boot rather than seed a database that isn’t a test’s.

<a id="method.seed_once"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#897)

#### `pub fn seed_once<S, F>(self, seeder: S) -> Self`

where S: [Fn](https://doc.rust-lang.org/nightly/core/ops/function/trait.Fn.html)() -\> F, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html)\>\>,

Seed each test database once, when [`refresh_database`](#method.refresh_database "method laravel::foundation::ApplicationBuilder::refresh_database") builds it.

Every test then starts with the seeder’s rows in place:

``` rust
use laravel::foundation::ApplicationBuilder;

pub fn configure() -> ApplicationBuilder {
    Application::configure()
        .for_testing(env!("CARGO_MANIFEST_DIR"))
        .refresh_database()
        .seed_once(database)
}
```

The seeder runs after the migrations and commits its rows, and each test rolls back only its own changes. Laravel rebuilds and seeds a test database again when the application has recompiled, as `refresh_database` describes. Each seeder gets test databases of its own, named after the seeder, such as `laravel_test_database_1`. Tests that use different seeders can then run at the same time without rebuilding each other’s databases. A later `seed_once` call replaces an earlier one.

Without `refresh_database`, the application doesn’t start.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `seeder` isn’t a function marked [`#[seeder]`](../db/attr.seeder.md "attr laravel::db::seeder"). The attribute provides the name that the test databases use.

<a id="method.run"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#934)

#### `pub fn run(self) -> ExitCode`

Build the application, then run the console command given on the command line.

With no command, the application serves requests, as [`Application::run`](struct.Application.md#method.run "method laravel::foundation::Application::run") does. Call this from a binary’s `main`:

``` rust
use std::process::ExitCode;

fn main() -> ExitCode {
    laravel::Application::configure().run()
}
```

When the application can’t be built, `run` prints the [`StartupError`](enum.StartupError.md "enum laravel::foundation::StartupError"), and the process exits with status `1`.

<a id="method.create"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#954)

#### `pub fn create(self) -> Application`

Build the application, panicking if it can’t start.

Use this in tests and anywhere else a startup failure may panic. A binary’s `main` uses [`ApplicationBuilder::run`](#method.run "method laravel::foundation::ApplicationBuilder::run"), which prints the failure instead.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics with the [`StartupError`](enum.StartupError.md "enum laravel::foundation::StartupError") when the application can’t be built. The panic happens at startup and in every test, never in the middle of a request.

<a id="method.try_create"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#984)

#### `pub fn try_create(self) -> Result<Application, StartupError>`

Build the application, or return why it can’t be built.

For example, a test may check that a mistake stops the application from starting:

``` rust
use laravel::config::Env;
use laravel::foundation::StartupError;

let error = laravel::Application::configure()
    .replace_env(Env::from_iter([("APP_DEBUG", "maybe")]))
    .try_create()
    .unwrap_err();

assert!(matches!(error, StartupError::Env(_)));
```

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when environment variables are invalid for their settings, such as `APP_DEBUG=maybe`, or when routes are invalid, such as two routes for the same method and URI. Each error lists every problem of its kind. Building also checks console commands, scheduled tasks, ticks, log channels, drivers, and queue and mail settings, among others. Each [`StartupError`](enum.StartupError.md "enum laravel::foundation::StartupError") variant names one check.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ApplicationBuilder"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1378)

### `impl Debug for ApplicationBuilder`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1379)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
