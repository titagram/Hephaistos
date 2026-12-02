> Laravel Rust 0.1.4 · `laravel::foundation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/foundation/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1)

[laravel](../index.md)

# Module foundation 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/foundation/mod.rs#1)

The application: configuring, building, and running it.

Every Laravel application starts in `src/app.rs` with [`Application::configure`](struct.Application.md#method.configure "associated function laravel::foundation::Application::configure"). The [`ApplicationBuilder`](struct.ApplicationBuilder.md "struct laravel::foundation::ApplicationBuilder") it returns collects your providers, routes, middleware, and other settings. [`run`](struct.ApplicationBuilder.md#method.run "method laravel::foundation::ApplicationBuilder::run") then serves the application or runs a console command, and [`create`](struct.ApplicationBuilder.md#method.create "method laravel::foundation::ApplicationBuilder::create") builds the application for tests. A package registers services and routes of its own with a [`ServiceProvider`](trait.ServiceProvider.md "trait laravel::foundation::ServiceProvider").

To learn more, check out the [request lifecycle guide](../../manual/lifecycle.md) and the [package development guide](../../manual/packages.md).

<a id="structs"></a>

## Structs

[Application](struct.Application.md)  
A built application, with its configuration, services, routes, and providers.

[ApplicationBuilder](struct.ApplicationBuilder.md)  
Configures an [`Application`](struct.Application.md "struct laravel::foundation::Application").

[Inspiring](struct.Inspiring.md)  
Inspiring quotes, each written as `"The quote. - Its author"`.

[LogGuard](struct.LogGuard.md)  
Keeps the logger writing until it’s dropped.

[LogLayers](struct.LogLayers.md)  
Extra destinations for log events, alongside the configured channels.

[Providers](struct.Providers.md)  
The application’s service providers, in the order they run.

<a id="enums"></a>

## Enums

[Host](enum.Host.md)  
The kind of process that runs the application: the server, a queue worker, or a long-running command that runs [ticks](../task/struct.Ticks.md "struct laravel::task::Ticks").

[LoggingError](enum.LoggingError.md)  
Why the logger couldn’t be installed.

[StartupError](enum.StartupError.md)  
Why an application couldn’t be created.

<a id="traits"></a>

## Traits

[ServiceProvider](trait.ServiceProvider.md)  
Adds services, config, routes, and middleware to an application.

<a id="functions"></a>

## Functions

[host](fn.host.md)  
Returns the kind of process that runs the application.
