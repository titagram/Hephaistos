> Laravel Rust 0.1.4 · `laravel::foundation::Application` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/struct.Application.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#106)

[laravel](../index.md)::[foundation](index.md)

# Struct Application 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#106)

``` rust
pub struct Application { /* private fields */ }
```

A built application, with its configuration, services, routes, and providers.

Clones of an application share the same configuration, services, routes, and providers.

``` rust
use std::process::ExitCode;

use laravel::Application;
use laravel::routing::Router;

fn web(route: &mut Router) {
    route.get("/", || async { "Hello from Laravel for Rust" });
}

fn main() -> ExitCode {
    Application::configure()
        .with_routing(|routing, _| {
            routing.web(web);
        })
        .run()
}
```

[`Application::run`](#method.run "method laravel::foundation::Application::run") serves the application, or runs a console command such as `route:list`. In tests, send requests to the application directly with `get` and the other request methods of [`MakesHttpRequests`](../testing/trait.MakesHttpRequests.md "trait laravel::testing::MakesHttpRequests").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/console.rs#18)

### `impl Application`

<a id="method.run"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/console.rs#44)

#### `pub fn run(self) -> ExitCode`

Run the console command given on the command line, or serve the application when there’s no command.

Besides the commands that the application and its providers register, the framework’s own commands are built in, such as `serve`, `route:list`, and `key:generate`. The `list` command shows them all. Commands run in the application’s own binary, so they see its routes, as in `cargo run -- route:list`.

`run` starts its own async runtime, so call it from a synchronous `main`, outside any runtime. Inside a runtime, `run` fails with exit status `1`, so use [`serve`](#method.serve "method laravel::foundation::Application::serve") there instead.

`run` first loads `.env` into the process’s environment, for libraries that read the environment directly. Call it from `main` before you start threads of your own.

`run` also installs the application’s [logger](#method.init_logging "method laravel::foundation::Application::init_logging"). If a log channel can’t be written, such as a `daily` channel whose directory isn’t writable, `run` stops with exit status `1` rather than run without logs. If a `tracing` subscriber was installed before `run`, `run` keeps that subscriber.

Once a command finishes, admitted [background work](../task/fn.background.md "fn laravel::task::background") gets up to the `server` section’s `shutdown_timeout` to finish before the process exits. `run` cuts the work off at that deadline, or on Ctrl+C or `SIGTERM`, and keeps the command’s exit code either way. A second after that, the process exits without waiting for blocking work that’s still running.

<a id="method.serve"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/console.rs#192)

#### `pub async fn serve(self, address: impl ToSocketAddrs) -> Result<()>`

Boot the application, then serve it until Ctrl+C or `SIGTERM` tells it to stop.

Process managers and containers stop the application with `SIGTERM`. Stopping is graceful. The server stops accepting connections, and requests in progress get up to the `server` section’s `shutdown_timeout` to finish, so a deploy doesn’t cut them off. After that, the server answers requests that are still running with a `503`, even if the runtime keeps running other work.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the application fails to boot, or when the server can’t bind its address.

<a id="impl-Application-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#145)

### `impl Application`

<a id="method.init_logging"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/logging.rs#162)

#### `pub fn init_logging(&self) -> Result<LogGuard, LoggingError>`

Install the application’s logger.

From then on, the logger writes every `tracing` event from the application and its packages to each configured channel, and sends the event to the layers added with [`with_logging`](struct.ApplicationBuilder.md#method.with_logging "method laravel::foundation::ApplicationBuilder::with_logging"). [`Application::run`](#method.run "method laravel::foundation::Application::run") installs the logger for every command.

With the `opentelemetry` feature, the logger also exports spans when the [`opentelemetry`](../config/struct.Config.md#structfield.opentelemetry "field laravel::config::Config::opentelemetry") section enables exporting, or when the application set a [tracer provider](struct.LogLayers.md#method.tracer_provider "method laravel::foundation::LogLayers::tracer_provider").

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when the `daily` channel can’t write to its directory, when the OpenTelemetry exporter’s configuration is invalid, or when the process already has a `tracing` subscriber.

<a id="impl-Application-2"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#115)

### `impl Application`

<a id="method.configure"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#119)

#### `pub fn configure() -> ApplicationBuilder`

Start configuring an application.

The application reads its configuration from the environment and `.env` when it’s created.

<a id="method.boot"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#145)

#### `pub async fn boot(&self) -> Result<()>`

Boot the application by running every provider’s `boot` hook, then the application’s `booted` callbacks.

Booting doesn’t build services. Each service is built the first time something resolves it. Serving the application boots it first, and so does the first test request. Call `boot` yourself when you serve the application from [`Application::into_router`](#method.into_router "method laravel::foundation::Application::into_router").

The application boots once, and later calls return the result of the first boot.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns an error when a boot hook fails, when a service that a hook resolves fails to build, or when the default cache store isn’t defined after every provider and `booted` callback has run.

<a id="method.scope"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#174)

#### `pub async fn scope<T>(&self, callback: impl AsyncFnOnce() -> T) -> T`

Run work inside the application, the way the application runs a request.

Helpers such as [`resolve`](../fn.resolve.md "fn laravel::resolve"), [`url::route`](../url/fn.route.md "fn laravel::url::route"), and [`once`](../fn.once.md "fn laravel::once") work inside the async closure or function, and `once` keeps its results until the closure returns. There’s no request, so URLs start with `APP_URL`, and request helpers such as [`laravel::cookie`](../cookie/index.md "mod laravel::cookie") aren’t available.

``` rust
pub async fn current_team() -> laravel::Result<Option<String>> {
    laravel::once(|| async { Ok(laravel::resolve::<Teams>().await?.current().await) }).await
}

let team = app.scope(current_team).await;
```

`scope` boots the application first if it hasn’t booted yet.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the application fails to boot. To handle the error instead, call [`Application::boot`](#method.boot "method laravel::foundation::Application::boot") first.

<a id="method.resolve"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#204)

#### `pub async fn resolve<T: ?Sized + Send + Sync + 'static>(&self) -> Inject<T>`

Resolve one of the application’s services, using its binding’s lifetime.

Use this in code that holds the application instead of handling a request, such as a test that seeds data.

``` rust
let posts = app.resolve::<Posts>().await;
posts.create("Hello").await;
```

`resolve` boots the application first if it hasn’t booted yet. A singleton is built once, and a transient binding is built on every resolution. Resolving needs no scope. If a service’s methods use helpers such as [`url::route`](../url/fn.route.md "fn laravel::url::route"), [`once`](../fn.once.md "fn laravel::once"), or cache stores, call those methods inside [`scope`](#method.scope "method laravel::foundation::Application::scope"). Tests that take an `Application` argument already run in a scope.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the application fails to boot, when no service provider registered the service, or when building the service fails.

<a id="method.tick"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#243)

#### `pub async fn tick(&self, name: &str) -> Result<()>`

Run the [tick](../task/struct.Ticks.md "struct laravel::task::Ticks") named `name` once and return its result.

The tick runs in a context of its own, the way the server runs it, without checking its [`when`](../task/struct.Tick.md#method.when "method laravel::task::Tick::when") condition. Ticks don’t run on their own in tests, so call this to run one.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns the tick’s error, a panic in the tick as an error, or an error from resolving a service the tick injects.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics if the application fails to boot, or if no tick has this name.

``` rust
use laravel::time::ToSpan;

let app = laravel::Application::configure()
    .with_ticks(|ticks, _| {
        ticks.every(1.minute(), || async {}).name("prune-cache");
    })
    .create();

app.tick("prune-cache").await?;
```

<a id="method.host"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#258)

#### `pub fn host(&self) -> Option<Host>`

Returns the kind of process that runs the application, as [`foundation::host`](fn.host.md "fn laravel::foundation::host") does inside it.

Returns `None` until the server, a queue worker, or a command with the `with_ticks` option starts, and always in tests.

<a id="method.providers"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#270)

#### `pub const fn providers(&self) -> &Providers`

The service providers the application registered, in order, without the framework’s internal providers.

<a id="method.routes"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#276)

#### `pub fn routes(&self) -> &RouteTable`

The application’s routes.

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#282)

#### `pub fn config(&self) -> &Config`

The application’s configuration.

<a id="method.encrypter"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#320)

#### `pub fn encrypter(&self) -> Result<&Encrypter, KeyError>`

The application’s encrypter, built from `APP_KEY`, `APP_CIPHER`, and `APP_PREVIOUS_KEYS`.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns an error when the application has no encryption key, or when a key isn’t valid for the cipher.

<a id="method.into_router"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#327)

#### `pub fn into_router(self) -> Router`

Convert the application into its Axum router, to serve the application yourself.

Call [`boot`](#method.boot "method laravel::foundation::Application::boot") before serving the router.

<a id="impl-Application-3"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#109)

### `impl Application`

Methods that move the application’s clock, so a test can check what happens later without waiting, such as a signed URL or a session expiring.

``` rust
use laravel::testing::MakesHttpRequests;
use laravel::time::ToSpan;

app.travel(31.minutes());

app.get(url).await.assert_forbidden();
```

After any of these methods, the time that [`laravel::now`](../fn.now.md "fn laravel::now") returns stays where it stopped until you call [`travel_back`](#method.travel_back "method laravel::foundation::Application::travel_back"). Each application has its own clock, so tests that run at the same time don’t move each other’s clocks.

<a id="method.travel"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#120)

#### `pub fn travel(&self, amount: impl Into<ZonedDateTimeArithmetic>) -> &Self`

Move the application’s time forward by `amount`, and stop it there.

The amount is a [`Span`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Span.html "struct laravel::time::Span"), such as `5.minutes()` with [`ToSpan`](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/trait.ToSpan.html "trait laravel::prelude::ToSpan") in scope, or a `std::time::Duration`. A span may use calendar units such as `1.month()`, which the clock counts in UTC.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the new time is before 1970 or after 2554.

<a id="method.travel_to"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#138)

#### `pub fn travel_to(&self, time: impl Into<Timestamp>) -> &Self`

Move the application’s time to `time`, and stop it there.

The time is a [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime"), such as one from [`laravel::now`](../fn.now.md "fn laravel::now"), or a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"). The clock keeps a `ZonedDateTime`’s instant but not its time zone, so `laravel::now()` still returns UTC.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the time is before 1970 or after 2554.

<a id="method.freeze_time"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#145)

#### `pub fn freeze_time(&self) -> &Self`

Stop the application’s time where it is.

<a id="method.freeze_second"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#157)

#### `pub fn freeze_second(&self) -> &Self`

Stop the application’s time at the start of the current second.

Some databases store timestamps in whole seconds. Freezing at a whole second lets a test compare the application’s times with the stored ones exactly.

<a id="method.travel_back"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#164)

#### `pub fn travel_back(&self) -> &Self`

Return the application’s time to the present, so it follows the system clock again.

<a id="impl-Application-4"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#194)

### `impl Application`

Methods that replace a service with a fake, such as a payment client that records charges instead of making them.

``` rust
use std::sync::Arc;
use laravel::testing::MakesHttpRequests;

let billing = Arc::new(FakeBilling::default());
app.swap_as(Arc::clone(&billing) as Arc<dyn Billing>);

app.post("/checkout").await.assert_redirect();
billing.assert_charged(2_000);
```

After a swap, everything that resolves the service receives the replacement, including handlers, middleware, commands, and factories. Services that were already built with the original keep the original, so swap a service before you send the requests that use it.

<a id="method.swap"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#198)

#### `pub fn swap<T: Send + Sync + 'static>(&self, service: T) -> Arc<T> ⓘ`

Register `service` in place of the application’s `T`, and return a shared handle to it.

Keep the handle to make assertions on the fake, as in `let stripe = app.swap(Stripe::fake())`.

<a id="method.swap_as"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#209)

#### `pub fn swap_as<T: ?Sized + Send + Sync + 'static>( &self, service: Arc<T>, ) -> &Self`

Register a shared service in place of the application’s `T`.

`T` may be a trait object, as in `app.swap_as(fake as Arc<dyn Billing>)`. Keep your own clone of the `Arc` to make assertions on the fake.

<a id="impl-Application-5"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#244)

### `impl Application`

A method that runs one event listener, so a test can check it apart from the event’s other listeners.

``` rust
use std::sync::Mutex;
use laravel::container::Inject;
use laravel::event::Event;

struct OrderPlaced { order_id: u64 }

#[derive(Default)]
struct AuditLog(Mutex<Vec<u64>>);

async fn record_order(event: Event<OrderPlaced>, audit: Inject<AuditLog>) {
    audit.0.lock().unwrap().push(event.order_id);
}

let app = laravel::Application::configure()
    .replace_env(laravel::config::Env::default())
    .create();
laravel::testing::__run(async {
    let audit = app.swap(AuditLog::default());

    app.listener(record_order, OrderPlaced { order_id: 42 }).await.unwrap();

    assert_eq!(*audit.0.lock().unwrap(), [42]);
});
```

<a id="method.listener"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#257)

#### `pub async fn listener<E, Args>( &self, listener: impl Listener<E, Args>, event: E, ) -> Result<()>`

where E: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

Run `listener` with `event` in a fresh context of the application.

The listener resolves its services as it would during a dispatch, and the event’s other listeners don’t run. A queued listener pushes its job as a dispatch would. In the `testing` environment, every job goes to the default connection, even when the listener names another one. That connection is `sync` unless the test sets `QUEUE_CONNECTION`, so the job runs before this method returns.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns the listener’s error or an error resolving its services. For a queued listener, also returns the queue’s error.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#105)

### `impl Clone for Application`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#105)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#105)

### `impl Debug for Application`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#105)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-InteractsWithDatabase-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#124)

### `impl InteractsWithDatabase for Application`

<a id="method.seed"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#126)

#### `fn seed<S, F>(&self, seeder: S) -> impl Future<Output = ()> + Send + 'static`

where S: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> F + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static, F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](../type.Result.md)\<[()](https://doc.rust-lang.org/nightly/std/primitive.unit.html)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Run a seeder in the test’s transaction, so its rows roll back when the test ends. [Read more](../testing/trait.InteractsWithDatabase.md#tymethod.seed)

<a id="method.assert_database_has"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#144)

#### `fn assert_database_has( &self, table: &str, columns: impl Serialize, ) -> DatabaseAssertion`

Assert that the table has a row whose columns have the given values.

<a id="method.assert_database_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#149)

#### `fn assert_database_missing( &self, table: &str, columns: impl Serialize, ) -> DatabaseAssertion`

Assert that the table has no row whose columns have the given values.

<a id="method.assert_database_count"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#154)

#### `fn assert_database_count(&self, table: &str, count: u64) -> DatabaseAssertion`

Assert that the table has exactly `count` rows.

<a id="method.assert_model_exists"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#159)

#### `fn assert_model_exists<M: Model>(&self, model: &M) -> DatabaseAssertion`

Assert that the model’s table, on the model’s connection, has a row with the model’s key.

<a id="method.assert_model_missing"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#164)

#### `fn assert_model_missing<M: Model>(&self, model: &M) -> DatabaseAssertion`

Assert that the model’s table, on the model’s connection, has no row with the model’s key.

<a id="method.assert_database_empty"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/database.rs#111)

#### `fn assert_database_empty(&self, table: &str) -> DatabaseAssertion`

Assert that the table has no rows.

<a id="impl-MakesConsoleRequests-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#75)

### `impl MakesConsoleRequests for Application`

<a id="method.command"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#77)

#### `fn command(&self, command: &str) -> TestCommand`

Run a command line, such as `"greet 'Taylor Otwell'"`. [Read more](../testing/trait.MakesConsoleRequests.md#tymethod.command)

<a id="method.command_args"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#86)

#### `fn command_args<I, S>(&self, arguments: I) -> TestCommand`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\>,

Run a command with exact arguments, starting with its name, such as `["import", "data/users.csv"]`. [Read more](../testing/trait.MakesConsoleRequests.md#tymethod.command_args)

<a id="impl-MakesHttpRequests-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#86)

### `impl MakesHttpRequests for Application`

<a id="method.request"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#88)

#### `fn request(&self, method: Method, uri: impl AsRef<str>) -> TestRequest`

Send a request with any method to the application.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#57)

#### `fn get(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `GET` request to the application.

<a id="method.post"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#63)

#### `fn post(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `POST` request to the application.

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#69)

#### `fn put(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `PUT` request to the application.

<a id="method.patch"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#75)

#### `fn patch(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `PATCH` request to the application.

<a id="method.delete"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/request.rs#81)

#### `fn delete(&self, uri: impl AsRef<str>) -> TestRequest`

Send a `DELETE` request to the application.

<a id="impl-RunsJobs-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#66)

### `impl RunsJobs for Application`

<a id="method.job"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#67)

#### `fn job<J: Job>(&self, job: J) -> TestJob<J>`

Run one attempt of `job`. The attempt is the job’s first unless [`TestJob::attempt`](../testing/struct.TestJob.md#method.attempt "method laravel::testing::TestJob::attempt") sets another number.

<a id="method.callback"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/queue.rs#76)

#### `fn callback<C: Callback>(&self, callback: C) -> TestCallback<C>`

Prepare a call to one of `callback`’s methods, as a worker makes when a batch or chain reaches that point. [Read more](../testing/trait.RunsJobs.md#tymethod.callback)

<a id="impl-RunsWorkflows-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#56)

### `impl RunsWorkflows for Application`

<a id="method.workflow"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/workflow.rs#57)

#### `fn workflow<W: Workflow>(&self, workflow: W) -> TestWorkflow<W>`

Start a run of `workflow` in the application’s workflow store, and advance it once.
