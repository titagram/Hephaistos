> Laravel Rust 0.1.4 · `laravel::model::Users` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.Users.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#78)

[laravel](../index.md)::[model](index.md)

# Struct Users 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#78)

``` rust
pub struct Users<M>(/* private fields */);
```

The [`UserProvider`](../auth/trait.UserProvider.md "trait laravel::auth::UserProvider") for a model that derives [`Authenticatable`](../auth/trait.Authenticatable.md "trait laravel::auth::Authenticatable").

The session guard uses the model’s queries to find users. Register the provider in `with_auth`:

``` rust
use laravel::auth::{Authenticatable, RememberToken};
use laravel::hash::PasswordHash;
use laravel::model::{self, model};

#[model]
#[derive(Authenticatable)]
pub struct User {
    pub id: i64,
    pub email: String,
    #[serde(skip)]
    pub password: PasswordHash,
    #[serde(skip)]
    pub remember_token: Option<RememberToken>,
}

laravel::Application::configure().with_auth(|auth, _| {
    auth.session::<model::Users<User>>();
});
```

The provider finds a logged-in user by the model’s key. It finds a user who is logging in by the `email` field, or by the field marked `#[auth(username)]`. A model with neither field doesn’t compile:

[ⓘ](struct.Users.md)

``` rust
#[model]
#[derive(Authenticatable)]
pub struct User {
    pub id: i64,
    pub username: String,
    #[serde(skip)]
    pub password: PasswordHash,
    #[serde(skip)]
    pub remember_token: Option<RememberToken>,
}

laravel::Application::configure().with_auth(|auth, _| {
    auth.session::<model::Users<User>>();
});
```

When the provider saves a new password or an email verification, it updates the model the same way `update!` does. It runs the `updating` hook, sets `updated_at`, and dispatches [`Updated`](struct.Updated.md "struct laravel::model::Updated"). When it saves a new remember token, it writes only the token’s column. It runs no hook, dispatches no event, and leaves `updated_at` unchanged.

The provider doesn’t restrict which users may log in. To keep some users out, such as suspended accounts, implement [`UserProvider`](../auth/trait.UserProvider.md "trait laravel::auth::UserProvider") for your own service using the model’s queries.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Users%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#80)

### impl\<M\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Users](struct.Users.md)\<M\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#81)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-UserProvider-for-Users%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#86)

### impl\<M\> [UserProvider](../auth/trait.UserProvider.md) for [Users](struct.Users.md)\<M\>

where M: [Model](trait.Model.md) + [Authenticatable](../auth/trait.Authenticatable.md)\<Id = \<M as [Model](trait.Model.md)\>::[Key](trait.Model.md#associatedtype.Key)\> + DerivedAuthenticatable,

<a id="associatedtype.User"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#90)

#### `type User = M`

The users this provider finds.

<a id="method.find"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#92)

#### `async fn find(&self, id: &M::Key) -> Result<Option<M>>`

Finds the user with this ID, which the session or a remember cookie holds. The guard calls `find` on every request that asks for the user. [Read more](../auth/trait.UserProvider.md#tymethod.find)

<a id="method.find_for_login"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#100)

#### `async fn find_for_login(&self, login: &str) -> Result<Option<M>>`

Finds the user who logs in as `login`, such as by their email address. [Read more](../auth/trait.UserProvider.md#tymethod.find_for_login)

<a id="method.update_password"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#123)

#### `async fn update_password(&self, user: &M, password: &PasswordHash) -> Result<()>`

Stores the user’s new password hash. [Read more](../auth/trait.UserProvider.md#tymethod.update_password)

<a id="method.update_remember_token"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#130)

#### `async fn update_remember_token(&self, user: &M, token: &str) -> Result<()>`

Stores the user’s new remember token. [Read more](../auth/trait.UserProvider.md#tymethod.update_remember_token)

<a id="method.mark_email_as_verified"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#142)

#### `async fn mark_email_as_verified(&self, user: &M) -> Result<()>`

Records that the user has verified their email address, such as by setting `email_verified_at` to the current time. \[`EmailVerification::verify`\] calls it for a user type that derives [`MustVerifyEmail`](../auth/trait.MustVerifyEmail.md "trait laravel::auth::MustVerifyEmail"). [Read more](../auth/trait.UserProvider.md#method.mark_email_as_verified)
