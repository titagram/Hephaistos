> Laravel Rust 0.1.4 · `laravel::context` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/context.rs#1)

[laravel](../index.md)

# Module context 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/context.rs#1)

The context of the work at hand: a request, a console command, a job, or work run with [`Application::scope`](../foundation/struct.Application.md#method.scope "method laravel::foundation::Application::scope").

Helpers such as [`config`](../fn.config.md "fn laravel::config"), [`resolve`](../fn.resolve.md "fn laravel::resolve"), and [`url::route`](../url/fn.route.md "fn laravel::url::route") need the application, and passing it through every function would be tedious. Instead, they read the current [`Context`](struct.Context.md "struct laravel::context::Context"), which the framework sets up for each request and command it runs.

- Most helpers need only the application, so they work in any context.
- [`cookie`](../cookie/index.md "mod laravel::cookie")’s functions and the referer that [`Redirect::back`](../http/struct.Redirect.md#method.back "associated function laravel::http::Redirect::back") uses need a request.
- [`once`](../fn.once.md "fn laravel::once") and [`once_for`](../fn.once_for.md "fn laravel::once_for") memoize a value for as long as the context lasts.
- [`add`](fn.add.md "fn laravel::context::add") and its siblings attach values to the context. Every log line written in the context carries the values you [`add`](fn.add.md "fn laravel::context::add").

A task spawned with `tokio::spawn` has no context, so helpers in it panic. Spawn it with [`task::spawn`](../task/fn.spawn.md "fn laravel::task::spawn"), or wrap its future in [`Context::scope`](struct.Context.md#method.scope "method laravel::context::Context::scope").

See the [context guide](../../manual/context.md).

<a id="structs"></a>

## Structs

[Context](struct.Context.md)  
The context of one unit of work: a request, a console command, a job, or work run with `Application::scope`.

<a id="functions"></a>

## Functions

[add](fn.add.md)  
Adds a value to the current context, such as the user or tenant that a request is for.

[add_hidden](fn.add_hidden.md)  
Adds a value to the current context that log lines don’t carry, such as a token that only your own code reads.

[all](fn.all.md)  
Returns every value added to the current context with [`add`](fn.add.md "fn laravel::context::add"), without the hidden ones.

[forget](fn.forget.md)  
Removes the value added with [`add`](fn.add.md "fn laravel::context::add") for `key`, so later log lines don’t carry it.

[forget_hidden](fn.forget_hidden.md)  
Removes the value added with [`add_hidden`](fn.add_hidden.md "fn laravel::context::add_hidden") for `key`.

[get](fn.get.md)  
Returns the value added to the current context with [`add`](fn.add.md "fn laravel::context::add"), or `None` if the key has no value or the value doesn’t deserialize as a `T`.

[get_hidden](fn.get_hidden.md)  
Returns the value added to the current context with [`add_hidden`](fn.add_hidden.md "fn laravel::context::add_hidden"), or `None` if the key has no hidden value or the value doesn’t deserialize as a `T`.

[has](fn.has.md)  
Returns whether the current context has a value for `key`, added with [`add`](fn.add.md "fn laravel::context::add"). Hidden values don’t count.

[once](fn.once.md)  
Computes a value once per [context](struct.Context.md "struct laravel::context::Context") and returns a clone of it.

[once_for](fn.once_for.md)  
Computes a value once per [context](struct.Context.md "struct laravel::context::Context") and key, and returns a clone of it.
