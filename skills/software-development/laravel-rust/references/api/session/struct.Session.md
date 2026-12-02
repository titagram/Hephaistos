> Laravel Rust 0.1.4 · `laravel::session::Session` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/struct.Session.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#49)

[laravel](../index.md)::[session](index.md)

# Struct Session 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#49)

``` rust
pub struct Session { /* private fields */ }
```

The current request’s session. Clones share the same session.

The session keeps changes in memory, and [`StartSession`](struct.StartSession.md "struct laravel::session::StartSession") saves them when the response is sent.

As a handler or middleware argument, `Session` is the request’s session. On a route without a session, such as a route outside the `web` group, the request fails with a `500`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#106)

### `impl Session`

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#140)

#### `pub fn id(&self) -> String`

The session ID. With every driver, the ID lasts across requests until [`regenerate`](../prelude/struct.Session.md#method.regenerate "method laravel::prelude::Session::regenerate") or [`invalidate`](../prelude/struct.Session.md#method.invalidate "method laravel::prelude::Session::invalidate") replaces it.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#148)

#### `pub fn get<T>(&self, key: &str) -> Option<T>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

The value at a dot-notation key, such as `get::<String>("user.name")`. Returns `None` when the key is missing or its value isn’t a `T`. A numeric segment reads a list’s item, as in `cart.items.0`.

<a id="method.old"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#166)

#### `pub fn old<T>(&self, path: &str) -> Option<T>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

The input that a previous form submission flashed, such as a submission that failed validation, at a dot-notation path. Returns `None` when the field wasn’t submitted or its value isn’t a `T`. Reading the input doesn’t consume it.

``` rust
let email: Option<String> = session.old("email");
let tags = session.old::<Vec<String>>("tags").unwrap_or_default();
```

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#174)

#### `pub fn has(&self, key: &str) -> bool`

Whether the session has a non-null value for the key.

<a id="method.exists"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#180)

#### `pub fn exists(&self, key: &str) -> bool`

Whether the session has the key, even with a null value.

<a id="method.put"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#190)

#### `pub fn put(&self, key: &str, value: impl Serialize)`

Store a value at a dot-notation key, creating the nested objects that the key names. A numeric segment replaces a list’s item, or appends an item when the segment is the list’s next index.

A value that can’t be serialized as JSON, such as a map whose keys aren’t strings, isn’t stored, and `put` logs an error.

<a id="method.pull"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#198)

#### `pub fn pull<T>(&self, key: &str) -> Option<T>`

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html),

Remove the value at a key and return it. Returns `None` when the key is missing. A value that isn’t a `T` stays in the session.

<a id="method.forget"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#207)

#### `pub fn forget(&self, key: &str)`

Remove the value at a dot-notation key. A list’s item becomes `null` instead of being removed, so the items after it keep their indexes.

<a id="method.flush"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#213)

#### `pub fn flush(&self)`

Remove every value except the CSRF token. Forms and the `XSRF-TOKEN` cookie keep sending that token until the session is invalidated.

<a id="method.all"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#220)

#### `pub fn all(&self) -> Map<String, Value>`

A copy of every value in the session, including the framework’s own keys, such as `_token` and `_flash`.

<a id="method.flash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#227)

#### `pub fn flash(&self, key: &str, value: impl Serialize)`

Store a value for only the current and next requests, such as a status message after a redirect. As with [`put`](../prelude/struct.Session.md#method.put "method laravel::prelude::Session::put"), a value that can’t be serialized is logged and dropped.

<a id="method.now"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#240)

#### `pub fn now(&self, key: &str, value: impl Serialize)`

Store a value for only the current request. As with [`put`](../prelude/struct.Session.md#method.put "method laravel::prelude::Session::put"), a value that can’t be serialized is logged and dropped.

<a id="method.reflash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#251)

#### `pub fn reflash(&self)`

Keep all of the current flash data for another request.

<a id="method.keep"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#259)

#### `pub fn keep(&self, keep: impl IntoIterator<Item = impl AsRef<str>>)`

Keep some of the current flash data for another request, such as `session.keep(["status"])`.

<a id="method.token"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#268)

#### `pub fn token(&self) -> String`

The session’s CSRF token, or an empty string when it has none.

<a id="method.regenerate_token"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#277)

#### `pub fn regenerate_token(&self) -> Result<(), Error>`

Generate a new CSRF token.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the operating system can’t provide random bytes.

<a id="method.regenerate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#293)

#### `pub fn regenerate(&self) -> Result<(), Error>`

Give the session a new ID and CSRF token, keeping its data. Call `regenerate` when a user logs in, to prevent session fixation.

[`StartSession`](struct.StartSession.md "struct laravel::session::StartSession") destroys the data stored under the old ID, so a cookie that holds the old ID starts an empty session. The `cookie` driver stores nothing on the server, so with that driver, a copy of an earlier cookie still works until it expires.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the operating system can’t provide random bytes.

<a id="method.invalidate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#307)

#### `pub fn invalidate(&self) -> Result<(), Error>`

Remove all data and give the session a new ID and CSRF token, such as when a user logs out. [`StartSession`](struct.StartSession.md "struct laravel::session::StartSession") destroys the data stored under the old ID, except with the `cookie` driver, which stores nothing on the server.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the operating system can’t provide random bytes.

<a id="method.previous_url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#320)

#### `pub fn previous_url(&self) -> Option<String>`

The full URL of the last `GET` page this session visited, or `None` before the first visit. [`StartSession`](struct.StartSession.md "struct laravel::session::StartSession") records the URL after each routed `GET` request that isn’t an `XMLHttpRequest` or a prefetch.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Session"></a>



### `impl Clone for Session`

<a id="method.clone"></a>



#### `fn clone(&self) -> Session`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#405)

### `impl Debug for Session`

A session ID grants the same access as the user’s password, so `Debug` doesn’t show it.

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#406)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-FromRequestParts%3CS%3E-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#81)

### impl\<S\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Session](../prelude/struct.Session.md)

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#82)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#84)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<Session, Error>`

Perform the extraction.

<a id="impl-Session-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#994)

### `impl Session for Session`

Inertia keeps its flash data and validation errors in the request’s [`Session`](../prelude/struct.Session.md "struct laravel::prelude::Session").

<a id="method.get-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#995)

#### `async fn get(&self, key: &str) -> Option<Value>`

Get a value.

<a id="method.put-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#999)

#### `async fn put(&self, key: &str, value: Value)`

Store a value.

<a id="method.pull-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#1003)

#### `async fn pull(&self, key: &str) -> Option<Value>`

Get a value and remove it from the session.

<a id="method.forget-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#1025)

#### `async fn forget(&self, key: &str)`

Remove a value.

<a id="impl-SessionInternals-for-Session"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#69)

### `impl SessionInternals for Session`

<a id="method.of"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#70)

#### `fn of(context: &Context) -> Option<Session>`

The session of the request that `context` belongs to. Returns `None` when the request has no session, or when `context` doesn’t belong to a request.

<a id="method.destroy_other_sessions"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/mod.rs#76)

#### `fn destroy_other_sessions(&self, user_id: Value)`

Destroy the other stored sessions of the user whose ID is `user_id` once this one is saved.
