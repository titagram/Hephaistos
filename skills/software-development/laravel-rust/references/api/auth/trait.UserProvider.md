> Laravel Rust 0.1.4 · `laravel::auth::UserProvider` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/trait.UserProvider.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#336)

[laravel](../index.md)::[auth](index.md)

# Trait UserProvider 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#336)

``` rust
pub trait UserProvider:
    Send
    + Sync
    + 'static {
    type User: Authenticatable;

    // Required methods
    fn find(
        &self,
        id: &<Self::User as Authenticatable>::Id,
    ) -> impl Future<Output = Result<Option<Self::User>, Error>> + Send;
    fn find_for_login(
        &self,
        login: &str,
    ) -> impl Future<Output = Result<Option<Self::User>, Error>> + Send;
    fn update_password(
        &self,
        user: &Self::User,
        password: &PasswordHash,
    ) -> impl Future<Output = Result<(), Error>> + Send;
    fn update_remember_token(
        &self,
        user: &Self::User,
        token: &str,
    ) -> impl Future<Output = Result<(), Error>> + Send;

    // Provided method
    fn mark_email_as_verified(
        &self,
        user: &Self::User,
    ) -> impl Future<Output = Result<(), Error>> + Send { ... }
}
```

Finds and updates an application’s users, for a guard.

For a [model](../model/index.md) user, register the session guard with [`model::Users`](../model/struct.Users.md), which implements this trait. For users stored some other way, or found with conditions such as a suspended account, implement it for a [service](../container/index.md "mod laravel::container"), such as a `Users` repository, and register the session guard for it with [`AuthConfig::session`](struct.AuthConfig.md#method.session "method laravel::auth::AuthConfig::session"). The container resolves the service when a request first uses the guard.

``` rust
use laravel::auth::{Authenticatable, UserProvider};
use laravel::db;
use laravel::hash::PasswordHash;

#[derive(Clone, db::FromRow)]
pub struct User {
    pub id: i64,
    pub email: String,
    pub password: Option<PasswordHash>,
    pub remember_token: Option<String>,
}

pub struct Users;

impl UserProvider for Users {
    type User = User;

    async fn find(&self, id: &i64) -> laravel::Result<Option<User>> {
        db::query!("select * from users where id = {id}").select_one_as().await
    }

    async fn find_for_login(&self, email: &str) -> laravel::Result<Option<User>> {
        db::query!("select * from users where email = {email}").select_one_as().await
    }

    async fn update_password(&self, user: &User, password: &PasswordHash) -> laravel::Result<()> {
        let id = user.id;
        db::query!("update users set password = {password} where id = {id}").update().await?;
        Ok(())
    }

    async fn update_remember_token(&self, user: &User, token: &str) -> laravel::Result<()> {
        let id = user.id;
        db::query!("update users set remember_token = {token} where id = {id}").update().await?;
        Ok(())
    }
}
```

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.User"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#338)

#### `type User: Authenticatable`

The users this provider finds.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.find"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#350)

#### `fn find( &self, id: &<Self::User as Authenticatable>::Id, ) -> impl Future<Output = Result<Option<Self::User>, Error>> + Send`

Finds the user with this ID, which the session or a remember cookie holds. The guard calls `find` on every request that asks for the user.

Add the conditions that a logged-in user must keep meeting here, such as an account that isn’t suspended. When `find` returns `None`, the guard logs the user out.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the user can’t be looked up, such as when the database is down. A missing user is `Ok(None)`.

<a id="tymethod.find_for_login"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#363)

#### `fn find_for_login( &self, login: &str, ) -> impl Future<Output = Result<Option<Self::User>, Error>> + Send`

Finds the user who logs in as `login`, such as by their email address.

Add the conditions that a user must meet to log in here, such as belonging to the current tenant, so that a user who doesn’t meet them isn’t found. These conditions don’t log out users who are already logged in. To log out users who stop meeting a condition, such as users whose account is suspended, add the condition to [`find`](#tymethod.find "method laravel::auth::UserProvider::find") too.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the user can’t be looked up. A missing user is `Ok(None)`.

<a id="tymethod.update_password"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#370)

#### `fn update_password( &self, user: &Self::User, password: &PasswordHash, ) -> impl Future<Output = Result<(), Error>> + Send`

Stores the user’s new password hash.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the hash can’t be stored.

<a id="tymethod.update_remember_token"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#377)

#### `fn update_remember_token( &self, user: &Self::User, token: &str, ) -> impl Future<Output = Result<(), Error>> + Send`

Stores the user’s new remember token.

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Fails when the token can’t be stored.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.mark_email_as_verified"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#418)

#### `fn mark_email_as_verified( &self, user: &Self::User, ) -> impl Future<Output = Result<(), Error>> + Send`

Records that the user has verified their email address, such as by setting `email_verified_at` to the current time. \[`EmailVerification::verify`\] calls it for a user type that derives [`MustVerifyEmail`](trait.MustVerifyEmail.md "trait laravel::auth::MustVerifyEmail").

``` rust
use laravel::db;

impl UserProvider for Users {
    // ...

    async fn mark_email_as_verified(&self, user: &User) -> laravel::Result<()> {
        let id = user.id;
        db::query!("UPDATE users SET email_verified_at = CURRENT_TIMESTAMP WHERE id = {id}").update().await?;
        Ok(())
    }
}
```

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Fails when the change can’t be stored. The default implementation always fails with a server error that names the provider and tells you to implement this method.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-UserProvider-for-Users%3CM%3E"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#86)

### impl\<M\> [UserProvider](trait.UserProvider.md) for [Users](../model/struct.Users.md)\<M\>

where M: [Model](../model/trait.Model.md) + [Authenticatable](trait.Authenticatable.md)\<Id = \<M as [Model](../model/trait.Model.md)\>::[Key](../model/trait.Model.md#associatedtype.Key)\> + DerivedAuthenticatable,

<a id="associatedtype.User-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/model/users.rs#90)

#### `type User = M`
