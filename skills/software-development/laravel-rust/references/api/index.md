> Laravel Rust 0.1.4 · `laravel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/lib.rs#1)

# Crate laravel 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/lib.rs#1)

<a id="laravel-for-rust"></a>

## [§](#laravel-for-rust)Laravel for Rust

A full-stack web framework for Rust.

Most web applications need the same things: routing, validation, sessions, a database, queues, mail, and tests that exercise them. Laravel provides them in one crate, configured from the environment. This application serves a home page and a form handler that redirects back to it:

``` rust
use std::process::ExitCode;

use laravel::prelude::*;

async fn home() -> &'static str {
    "Welcome to Laravel for Rust"
}

#[laravel::input]
struct Profile {
    name: Option<String>,
}

async fn store(request: Request) -> laravel::Result<Redirect> {
    let name = request.parse::<Profile>()?.name.or_abort(422)?;
    // ...
    Ok(Redirect::route(home, ()))
}

fn web(route: &mut Router) {
    route.get("/", home);
    route.post("/users", store);
}

fn main() -> ExitCode {
    Application::configure()
        .with_routing(|routing, _| {
            routing.web(web);
        })
        .run()
}
```

An application starts with [`Application`](foundation/struct.Application.md "struct laravel::foundation::Application"), and the [`prelude`](prelude/index.md "mod laravel::prelude") imports the types and traits most handlers use. The [documentation](../manual/installation.md) has a guide for each feature.

Laravel is built on [Axum](https://docs.rs/axum). Handlers are Axum handlers, and any Axum extractor or tower layer works. The crate re-exports [`axum`](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/index.html "mod axum") for applications that need to use Axum directly.

<a id="features"></a>

## [§](#features)Features

| Feature                                                  | Enables                                                                                               |
|----------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `inertia` (default)                                      | [Inertia](https://inertiajs.com) pages, in `laravel::inertia`                                         |
| `minijinja` (default)                                    | `.html` views in Jinja’s syntax, rendered by MiniJinja                                                |
| `database-sqlite`, `database-postgres`, `database-mysql` | Database connections for each driver, in `laravel::db`, and models in `laravel::model`                |
| `redis`                                                  | Redis connections, in `laravel::redis`, and the `redis` cache store, session driver, and queue driver |
| `s3`                                                     | S3-compatible file storage                                                                            |
| `sqs`                                                    | The `sqs` and `cloud` queue drivers                                                                   |
| `ses`                                                    | The `ses` mail transport                                                                              |
| `opentelemetry`                                          | Trace export over OTLP, configured by the `OTEL_*` variables                                          |
| `reverb`                                                 | The `reverb:start` command, which runs a Reverb server for local development                          |
| `search`                                                 | Full-text search over models, in `laravel::search`. It needs a database driver feature too            |

Enabling `database` without a driver feature is a compile error, so enable a driver feature instead.

<a id="reexports"></a>

## Re-exports

`pub use crate::foundation::`[<code>Application</code>](foundation/struct.Application.md)`;`

`pub use `[<code>axum</code>](https://docs.rs/axum/0.8.9/x86_64-unknown-linux-gnu/axum/index.html)`;`

<a id="modules"></a>

## Modules

[auth](auth/index.md)  
Authentication: logging users in and out, and checking what they may do.

[broadcast](broadcast/index.md)  
Send your application’s events to the browser over WebSockets, so a page updates when an order ships or a teammate joins a room.

[cache](cache/index.md)  
Store slow results, such as a report or an API response, and read them back on later requests.

[config](config/index.md)  
Typed configuration sections, read from the environment.

[console](console/index.md)  
Write commands for jobs you run from a terminal or a scheduler, such as a nightly import or a one-off cleanup.

[container](container/index.md)  
The service container, which builds the application’s services and shares them with the code that needs them.

[context](context/index.md)  
The context of the work at hand: a request, a console command, a job, or work run with [`Application::scope`](foundation/struct.Application.md#method.scope "method laravel::foundation::Application::scope").

[cookie](cookie/index.md)  
Cookies, for small values the browser keeps between requests, such as a theme or a dismissed banner.

[crypt](crypt/index.md)  
Authenticated encryption with the application’s keys.

[db](db/index.md)  
Database connections, raw SQL, and transactions.

[embed](embed/index.md)  
Files compiled into the binary with [`embed!`](macro.embed.md "macro laravel::embed"), such as a package’s views and assets.

[errors](errors/index.md)  
Reporting and rendering errors.

[event](event/index.md)  
Events: typed values that listeners react to, with injected services.

[feature](feature/index.md)  
Feature flags let you ship code before everyone sees it, such as a new API that staff get first, then one customer in a hundred.

[foundation](foundation/index.md)  
The application: configuring, building, and running it.

[hash](hash/index.md)  
Password hashing with bcrypt.

[head](head/index.md)  
Search engines and link previews read a page’s `<head>`, so each page needs its own title, description, and share image, on top of defaults for the whole site.

[http](http/index.md)  
Requests, responses, and middleware for the routes your application serves, and the [`client`](http/client/index.md "mod laravel::http::client") for the requests it sends.

[inertia](inertia/index.md)  
[Inertia](https://inertiajs.com) lets you build a single-page app with React, Vue, or Svelte while your Rust handlers keep the routing, controllers, and data.

[lottery](lottery/index.md)  
Odds of something happening, such as cleaning up expired sessions on 2 requests in 100, or giving a user a feature during a gradual rollout.

[mail](mail/index.md)  
Send email through Resend, Amazon SES, or a transport of your own.

[model](model/index.md)  
Models, which are structs whose values are rows of a table, with typed columns and queries.

[notification](notification/index.md)  
Notify users by email, text message, Slack, and package [channels](notification/trait.Channel.md "trait laravel::notification::Channel").

[numeric](numeric/index.md)  
Numeric types for application code, available with or without the `database` feature.

[pagination](pagination/index.md)  
Pages of query results, with the links that move between them.

[prelude](prelude/index.md)  
The traits and types most handlers and route files use, in one import:

[process](process/index.md)  
Run other programs, such as `git`, `ffmpeg`, or a build script, and read what they wrote.

[queue](queue/index.md)  
Queues: jobs that run later, outside the request that dispatched them.

[rate_limit](rate_limit/index.md)  
Rate limits for your own code, such as how many messages a user may send a minute or how many times someone may guess a password.

[redis](redis/index.md)  
Talk to Redis for counters, queues, pub/sub, and anything else you keep in memory across processes.

[routing](routing/index.md)  
Every request your application answers starts with a route that maps its method and URI to a handler.

[schedule](schedule/index.md)  
Recurring tasks, such as a nightly report or an hourly cleanup, defined in Rust and run by a single cron entry.

[search](search/index.md)  
Full-text search over models, with the index kept in step with model writes.

[session](session/index.md)  
HTTP is stateless, so a session is how your application remembers a user from one request to the next, such as who is signed in or which message to show after a redirect.

[slack](slack/index.md)  
Build Slack messages with Block Kit, and handle their buttons and menus.

[sms](sms/index.md)  
Send text messages through Telnyx, or into the log.

[storage](storage/index.md)  
Keep the files your application stores, such as uploads and generated reports, on your server or in S3-compatible storage.

[str](str/index.md)  
String helpers, random strings, and identifiers.

[stream](stream/index.md)  
Streams: values that arrive over time, such as the events of an [`EventStream`](http/sse/struct.EventStream.md "struct laravel::http::sse::EventStream").

[task](task/index.md)  
Concurrent operations and tasks that keep the application’s context and tracing span.

[testing](testing/index.md)  
Tools for testing an application without starting a server.

[time](time/index.md)  
Dates and times.

[url](url/index.md)  
Generate URLs to routes, to paths, and to package assets.

[validation](validation/index.md)  
Validation for the input that requests submit.

[view](view/index.md)  
Views keep your HTML in templates under `resources/views`, apart from the handlers that gather the data a page displays.

[workflow](workflow/index.md)  
Durable workflows: a flow of steps written as one async function, which survives deploys, worker crashes, and sleeps of days in between.

<a id="macros"></a>

## Macros

[abort](macro.abort.md)  
Returns an HTTP error from the current function.

[embed](macro.embed.md)  
Embed a directory’s files in the binary as an [`Embedded`](embed/struct.Embedded.md "struct laravel::embed::Embedded").

<a id="structs"></a>

## Structs

[Error](struct.Error.md)  
An error that handlers and middleware can return.

<a id="constants"></a>

## Constants

[VERSION](constant.VERSION.md)  
The framework version.

<a id="traits"></a>

## Traits

[ErrorContext](trait.ErrorContext.md)  
Attaches developer-facing context to a fallible operation while keeping the original error’s type and caller location.

[OrAbort](trait.OrAbort.md)  
Converts a missing value into an HTTP error.

<a id="functions"></a>

## Functions

[abort](fn.abort.md)  
Creates an HTTP error with the given status, as a number or a [`StatusCode`](https://docs.rs/laravel-rust/0.1.4/laravel/http/struct.StatusCode.html "struct laravel::http::client::reqwest::StatusCode").

[abort_if](fn.abort_if.md)  
Returns an HTTP error with the given status when `condition` is true.

[abort_unless](fn.abort_unless.md)  
Returns an HTTP error with the given status unless `condition` is true.

[abort_with](fn.abort_with.md)  
Creates an HTTP error with the given status and message.

[config](fn.config.md)  
Returns the application’s configuration, from anywhere in the application.

[now](fn.now.md)  
The current time in UTC.

[once](fn.once.md)  
Computes a value once per [context](context/struct.Context.md "struct laravel::context::Context") and returns a clone of it.

[once_for](fn.once_for.md)  
Computes a value once per [context](context/struct.Context.md "struct laravel::context::Context") and key, and returns a clone of it.

[report](fn.report.md)  
Reports an error and lets the caller carry on.

[resolve](fn.resolve.md)  
Resolves a service from the container, from anywhere the application runs.

[view](fn.view.md)  
A view to render with some data, returned from a handler or rendered with [`View::render`](view/struct.View.md#method.render "method laravel::view::View::render").

<a id="types"></a>

## Type Aliases

[Result](type.Result.md)  
A `Result` whose error renders as an HTTP response.

<a id="attributes"></a>

## Attribute Macros

[input](attr.input.md)  
Declare a struct that a request fills.

[notification](attr.notification.md)  
Make a notification from the `impl` block that holds its `mail` and `sms` methods.

[once](attr.once.md)  
Remember an async function’s result for the rest of the [context](context/struct.Context.md "struct laravel::context::Context"), keyed by its arguments.

[query](attr.query.md)  
Declare a struct that a request’s query string fills.

[test](attr.test.md)  
Run a synchronous or asynchronous unit test, or an application test.

<a id="derives"></a>

## Derive Macros

[Enum](derive.Enum.md)  
Derive support for a fieldless enum as a model column, a form field, and a query value.

[Newtype](derive.Newtype.md)  
Derive support for a struct with one field, such as `struct Email(String)`, as the value of its field.
