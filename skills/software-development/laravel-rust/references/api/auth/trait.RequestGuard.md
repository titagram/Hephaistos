> Laravel Rust 0.1.4 · `laravel::auth::RequestGuard` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/trait.RequestGuard.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#490)

[laravel](../index.md)::[auth](index.md)

# Trait RequestGuard 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#490)

``` rust
pub trait RequestGuard:
    Send
    + Sync
    + 'static {
    type User: Authenticatable;

    // Required method
    fn user(
        &self,
        request: &Request,
    ) -> impl Future<Output = Result<Option<Self::User>, Error>> + Send;
}
```

Authenticates a request by the credentials it carries, such as an API key in its `Authorization` header, without a session.

A request guard is a [service](../container/index.md "mod laravel::container"). [`Authenticate::via`](struct.Authenticate.md#method.via "associated function laravel::auth::Authenticate::via") resolves it from the container and runs it for each request. [`Auth`](struct.Auth.md "struct laravel::auth::Auth") then returns the guard’s user in handlers and later middleware.

``` rust
use laravel::auth::RequestGuard;
use laravel::container::{Inject, singleton};
use laravel::http::Request;

#[singleton]
pub struct ApiKeys {
    #[inject]
    users: Inject<Users>,
}

impl RequestGuard for ApiKeys {
    type User = User;

    async fn user(&self, request: &Request) -> laravel::Result<Option<User>> {
        let Some(key) = request.bearer_token() else {
            return Ok(None);
        };

        self.users.find_by_api_key(key).await
    }
}
```

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.User"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#492)

#### `type User: Authenticatable`

The users this guard authenticates.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.user"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#499)

#### `fn user( &self, request: &Request, ) -> impl Future<Output = Result<Option<Self::User>, Error>> + Send`

The user the request authenticates as, or `None` when it doesn’t authenticate anyone.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the user can’t be looked up, such as when the database is down.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
