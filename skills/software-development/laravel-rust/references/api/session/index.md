> Laravel Rust 0.1.4 · `laravel::session` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/session/mod.rs#1)

[laravel](../index.md)

# Module session 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/session/mod.rs#1)

HTTP is stateless, so a session is how your application remembers a user from one request to the next, such as who is signed in or which message to show after a redirect.

A request’s [`Session`](../prelude/struct.Session.md "struct laravel::session::Session") holds its data and flash data. [`csrf_token`](fn.csrf_token.md "fn laravel::session::csrf_token") and [`csrf_field`](fn.csrf_field.md "fn laravel::session::csrf_field") put the session’s CSRF token in forms, and the [`SessionStore`](trait.SessionStore.md "trait laravel::session::SessionStore") trait adds drivers of your own. To learn more, check out the [session guide](../../manual/session.md).

The `web` middleware group starts a session for every request with [`StartSession`](struct.StartSession.md "struct laravel::session::StartSession"). To use the session, take a [`Session`](../prelude/struct.Session.md "struct laravel::session::Session") as a handler argument:

``` rust
use laravel::http::Redirect;
use laravel::session::Session;

async fn store(session: Session) -> Redirect {
    session.put("theme", "dark");
    session.flash("status", "Saved!");

    Redirect::back()
}
```

The configured [driver](../config/session/enum.Driver.md "enum laravel::config::session::Driver") decides where the data lives. It may be the encrypted session cookie itself, files, a database table, Redis, memory, or a store that an application or package registers.

Each request reads the session when it starts, and [`StartSession`](struct.StartSession.md "struct laravel::session::StartSession") saves the whole session when the request finishes. When two requests for the same session overlap, the one that finishes last overwrites the other’s changes, so keep data that concurrent requests change in a database.

<a id="macros"></a>

## Macros

[table](macro.table.md)  
Define a migration’s `migrate` function to create the `database` session driver’s table.

<a id="structs"></a>

## Structs

[Drivers](struct.Drivers.md)  
The session drivers that `SESSION_DRIVER` selects from. You may add a store of your own here.

[Identity](struct.Identity.md)  
Who a session belongs to, as of the request that saves it: the client’s IP address and user agent, and the ID of the user logged in with the session.

[MemoryStore](struct.MemoryStore.md)  
Keeps sessions in memory, for tests. This store is the `memory` driver.

[Session](struct.Session.md)  
The current request’s session. Clones share the same session.

[StartSession](struct.StartSession.md)  
Starts the session before the request is handled and saves it afterward, with the configured driver. The `web` group includes this middleware.

<a id="enums"></a>

## Enums

[Write](enum.Write.md)  
Whether a [`SessionStore::write`](trait.SessionStore.md#tymethod.write "method laravel::session::SessionStore::write") saves a session that the request read, or a new session.

<a id="traits"></a>

## Traits

[SessionStore](trait.SessionStore.md)  
Keeps session payloads by session ID. Implement it to add a session driver of your own.

<a id="functions"></a>

## Functions

[csrf_field](fn.csrf_field.md)  
A hidden `_token` input that holds the session’s CSRF token, for a form in a view.

[csrf_token](fn.csrf_token.md)  
The current session’s CSRF token, for a form’s `_token` field or the `X-CSRF-TOKEN` header of JavaScript requests.
