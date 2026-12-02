> Laravel Rust 0.1.4 · `laravel::session::SessionStore` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/trait.SessionStore.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#56)

[laravel](../index.md)::[session](index.md)

# Trait SessionStore 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#56)

``` rust
pub trait SessionStore:
    Send
    + Sync
    + 'static {
    // Required methods
    fn read(
        &self,
        id: &str,
        lifetime: Duration,
    ) -> impl Future<Output = Result<Option<String>, Error>> + Send;
    fn write(
        &self,
        id: &str,
        payload: String,
        lifetime: Duration,
        identity: &Identity,
        write: Write,
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn destroy(
        &self,
        id: &str,
    ) -> impl Future<Output = Result<(), Error>> + Send;

    // Provided methods
    fn destroy_others(
        &self,
        user_id: &Value,
        except: &str,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
    fn collect_garbage(
        &self,
        lifetime: Duration,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
}
```

Keeps session payloads by session ID. Implement it to add a session driver of your own.

The built-in drivers are `cookie`, `file`, [`memory`](struct.MemoryStore.md "struct laravel::session::MemoryStore"), `database`, and `redis`. A package adds another driver, such as Memcached, by implementing this trait and registering a named factory with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::session::Drivers::extend"):

``` rust
use std::time::Duration;

use laravel::session::{Identity, SessionStore, Write};

struct MemcachedStore { /* a client */ }

impl SessionStore for MemcachedStore {
    async fn read(&self, id: &str, lifetime: Duration) -> laravel::Result<Option<String>> {
        // get session:{id}...
    }

    async fn write(
        &self,
        id: &str,
        payload: String,
        lifetime: Duration,
        _identity: &Identity,
        write: Write,
    ) -> laravel::Result<()> {
        // For Write::Existing, `replace` session:{id} so a destroyed session stays destroyed.
        // Otherwise, `set` it. Memcached expires it after the lifetime, so there's no garbage
        // to collect...
    }

    async fn destroy(&self, id: &str) -> laravel::Result<()> {
        // delete session:{id}...
    }
}
```

Payloads arrive serialized, and encrypted when `SESSION_ENCRYPT` is on. IDs are 40 ASCII letters and digits, so they’re safe to use in file names and keys.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.read"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#63)

#### `fn read( &self, id: &str, lifetime: Duration, ) -> impl Future<Output = Result<Option<String>, Error>> + Send`

The payload of the session `id`. Returns `None` when the session is missing or has been idle longer than `lifetime`.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the store can’t be read. A missing or expired session isn’t an error.

<a id="tymethod.write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#78)

#### `fn write( &self, id: &str, payload: String, lifetime: Duration, identity: &Identity, write: Write, ) -> impl Future<Output = Result<(), Error>> + Send`

Store a session’s payload. Stores that expire data themselves may use `lifetime`. Stores that keep who a session belongs to may use `identity`, which describes the request that saves the session.

`write` is [`Write::Existing`](enum.Write.md#variant.Existing "variant laravel::session::Write::Existing") when [`read`](#tymethod.read "method laravel::session::SessionStore::read") found the session at the start of the request. Another request may have destroyed the session since then, such as by logging out. If the store can write to a session only while it’s still stored, it should do so, as the built-in stores do, so the destroyed session stays destroyed. For [`Write::New`](enum.Write.md#variant.New "variant laravel::session::Write::New"), such as for a new or regenerated ID, the store creates the session or overwrites an expired copy.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the store can’t be written.

<a id="tymethod.destroy"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#92)

#### `fn destroy(&self, id: &str) -> impl Future<Output = Result<(), Error>> + Send`

Remove the session `id`, such as after its ID was regenerated.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the store can’t be written. A missing session isn’t an error.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.destroy_others"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#105)

#### `fn destroy_others( &self, user_id: &Value, except: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Remove every session of the user whose ID is `user_id`, as [`Identity::user_id`](struct.Identity.md#method.user_id "method laravel::session::Identity::user_id") gives it, except the session `except`.

Laravel calls this method after writing the current session when a user changes or resets their password. The default does nothing, for stores that can’t find sessions by user. Those sessions stay stored, but they can’t log the user in, because they hold the old password’s fingerprint.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when the store can’t be written. The request carries on.

<a id="method.collect_garbage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#117)

#### `fn collect_garbage( &self, lifetime: Duration, ) -> impl Future<Output = Result<(), Error>> + Send`

Remove sessions that have been idle longer than `lifetime`. [`StartSession`](struct.StartSession.md "struct laravel::session::StartSession") calls this method on the requests that the session config’s lottery picks. The default does nothing, for stores that expire data themselves.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the store can’t be cleaned. The request carries on.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-SessionStore-for-Arc%3CS%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#133)

### impl\<S\> [SessionStore](trait.SessionStore.md) for [Arc](https://doc.rust-lang.org/nightly/alloc/rcs/arc/struct.Arc.html)\<S\>

where S: [SessionStore](trait.SessionStore.md),

<a id="method.read"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#134)

#### `async fn read( &self, id: &str, lifetime: Duration, ) -> Result<Option<String>, Error>`

<a id="method.write"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#138)

#### `async fn write( &self, id: &str, payload: String, lifetime: Duration, identity: &Identity, write: Write, ) -> Result<(), Error>`

<a id="method.destroy"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#149)

#### `async fn destroy(&self, id: &str) -> Result<(), Error>`

<a id="method.destroy_others-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#153)

#### `async fn destroy_others( &self, user_id: &Value, except: &str, ) -> Result<(), Error>`

<a id="method.collect_garbage-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#157)

#### `async fn collect_garbage(&self, lifetime: Duration) -> Result<(), Error>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-SessionStore-for-MemoryStore"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/session/store.rs#339)

### `impl SessionStore for MemoryStore`
