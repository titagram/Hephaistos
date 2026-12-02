> Laravel Rust 0.1.4 · `laravel::auth::MustVerifyEmail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/trait.MustVerifyEmail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/verification.rs#58)

[laravel](../index.md)::[auth](index.md)

# Trait MustVerifyEmail 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/verification.rs#58)

``` rust
pub trait MustVerifyEmail: Authenticatable + DerivedMustVerifyEmail {
    // Required methods
    fn email_for_verification(&self) -> &str;
    fn has_verified_email(&self) -> bool;
}
```

A user who verifies their email address before using parts of the application.

Derive it. The derive reads the `email` and `email_verified_at` fields:

``` rust
use laravel::auth::{Authenticatable, MustVerifyEmail, RememberToken};
use laravel::hash::PasswordHash;
use laravel::time::Timestamp;

#[derive(Clone, Authenticatable, MustVerifyEmail)]
pub struct User {
    pub id: i64,
    pub email: String,
    pub email_verified_at: Option<Timestamp>,
    pub password: Option<PasswordHash>,
    pub remember_token: Option<RememberToken>,
}
```

Deriving `MustVerifyEmail` turns on email verification for the session guard’s users. `EmailVerification` sends and checks verification links, and [`RequireVerifiedEmail`](struct.RequireVerifiedEmail.md "struct laravel::auth::RequireVerifiedEmail") keeps users who haven’t verified their email out of routes. The provider records each verification in [`UserProvider::mark_email_as_verified`](trait.UserProvider.md#method.mark_email_as_verified "method laravel::auth::UserProvider::mark_email_as_verified").

The email field is a `String`. The verification field is either a `bool` or an `Option` of a [`Timestamp`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.Timestamp.html "struct laravel::time::Timestamp"), a [`civil::DateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/civil/struct.DateTime.html "struct laravel::time::civil::DateTime"), or a [`ZonedDateTime`](https://docs.rs/laravel-rust/0.1.4/laravel/time/struct.ZonedDateTime.html "struct laravel::time::ZonedDateTime"). Mark fields with other names with `#[auth(email)]` or `#[auth(email_verified_at)]`. The derive is the only way to implement the trait, because it registers the user type with the session guard. It doesn’t support generic structs.

A struct without one of the two fields doesn’t compile:

[ⓘ](trait.MustVerifyEmail.md)

``` rust
#[derive(Clone, laravel::auth::MustVerifyEmail)]
pub struct User {
    pub email: String,
}
```

Neither does an implementation written by hand, which the session guard wouldn’t know about:

[ⓘ](trait.MustVerifyEmail.md)

``` rust
impl MustVerifyEmail for User {
    fn email_for_verification(&self) -> &str { &self.email }
    fn has_verified_email(&self) -> bool { true }
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.email_for_verification"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/verification.rs#61)

#### `fn email_for_verification(&self) -> &str`

The address that verification emails go to. A verification link works only while the user still has this address.

<a id="tymethod.has_verified_email"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/verification.rs#64)

#### `fn has_verified_email(&self) -> bool`

Whether the user has verified their email address.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
