> Laravel Rust 0.1.4 · `laravel::auth::Authenticatable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/trait.Authenticatable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#257)

[laravel](../index.md)::[auth](index.md)

# Trait Authenticatable 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#257)

``` rust
pub trait Authenticatable:
    Clone
    + Send
    + Sync
    + 'static {
    type Id: Serialize + DeserializeOwned + PartialEq + Send + Sync + 'static;

    const LOGIN_FIELD: &'static str = "email";

    // Required methods
    fn auth_id(&self) -> Self::Id;
    fn auth_password(&self) -> Option<&PasswordHash>;
    fn remember_token(&self) -> Option<&str>;
}
```

A user that can log in.

Derive it. The derive reads the `id`, `password`, and `remember_token` fields:

``` rust
use laravel::auth::{Authenticatable, RememberToken};
use laravel::hash::PasswordHash;

#[derive(Clone, Authenticatable)]
pub struct User {
    pub id: i64,
    pub email: String,
    pub password: Option<PasswordHash>,
    pub remember_token: Option<RememberToken>,
}
```

The ID field’s type is the [`Id`](#associatedtype.Id "associated type laravel::auth::Authenticatable::Id"). The password field is a [`PasswordHash`](../hash/struct.PasswordHash.md "struct laravel::hash::PasswordHash") or an `Option<PasswordHash>`, and the remember token field is a [`RememberToken`](struct.RememberToken.md "struct laravel::auth::RememberToken") or an `Option<RememberToken>`. Neither type implements `Serialize`, so a user that derives `Serialize` can’t send the hash or the token in a response by accident. Mark fields with other names with `#[auth(id)]`, `#[auth(password)]`, or `#[auth(remember_token)]`:

``` rust
use laravel::auth::{Authenticatable, RememberToken};
use laravel::hash::PasswordHash;

#[derive(Clone, Authenticatable)]
pub struct Member {
    #[auth(id)]
    pub member_id: String,
    #[auth(password)]
    pub password_hash: PasswordHash,
    #[auth(remember_token)]
    pub remember: Option<RememberToken>,
}
```

For a [model](../model/index.md) user, [`model::Users`](../model/struct.Users.md) finds the user who logs in by the `email` field. To log users in by another field, mark it with `#[auth(username)]`.

A struct without one of the three fields doesn’t compile:

[ⓘ](trait.Authenticatable.md)

``` rust
#[derive(Clone, laravel::auth::Authenticatable)]
pub struct User {
    pub id: i64,
    pub password: Option<laravel::hash::PasswordHash>,
}
```

Neither does a field of another type:

[ⓘ](trait.Authenticatable.md)

``` rust
#[derive(Clone, laravel::auth::Authenticatable)]
pub struct User {
    pub id: i64,
    pub password: String,
    pub remember_token: Option<laravel::auth::RememberToken>,
}
```

To compute these values another way, implement the trait yourself:

``` rust
use laravel::auth::Authenticatable;
use laravel::hash::PasswordHash;

#[derive(Clone)]
pub struct User {
    pub id: i64,
    pub credentials: Option<(PasswordHash, String)>,
}

impl Authenticatable for User {
    type Id = i64;

    fn auth_id(&self) -> i64 {
        self.id
    }

    fn auth_password(&self) -> Option<&PasswordHash> {
        self.credentials.as_ref().map(|(hash, _)| hash)
    }

    fn remember_token(&self) -> Option<&str> {
        self.credentials.as_ref().map(|(_, token)| token.as_str())
    }
}
```

<a id="provided-associated-consts"></a>

## Provided Associated Constants

<a id="associatedconstant.LOGIN_FIELD"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#264)

#### `const LOGIN_FIELD: &'static str = "email"`

The login form field that [`Auth::attempt`](struct.Auth.md#method.attempt "method laravel::auth::Auth::attempt") reports a failed login on. The derive sets it to the field marked `#[auth(username)]`, or else the email field. When you implement the trait yourself for a user who logs in by another field, set it to that field’s name.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Id"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#259)

#### `type Id: Serialize + DeserializeOwned + PartialEq + Send + Sync + 'static`

The user’s ID, as the session and the remember cookie store it.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.auth_id"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#267)

#### `fn auth_id(&self) -> Self::Id`

The ID that [`UserProvider::find`](trait.UserProvider.md#tymethod.find "method laravel::auth::UserProvider::find") finds the user by.

<a id="tymethod.auth_password"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#274)

#### `fn auth_password(&self) -> Option<&PasswordHash>`

The user’s password hash, or `None` for a user without a password. A user without a password, such as one who signs in through another service, can’t log in with a password.

The session and the remember cookie keep a fingerprint of the hash. When the hash changes, every session and remember cookie made before the change stops working.

<a id="tymethod.remember_token"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/mod.rs#277)

#### `fn remember_token(&self) -> Option<&str>`

The token that the user’s remember cookies hold, if the user has one.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
