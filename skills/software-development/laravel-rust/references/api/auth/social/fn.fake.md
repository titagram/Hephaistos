> Laravel Rust 0.1.4 · `laravel::auth::social::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#36)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/fake.rs#36)

``` rust
pub fn fake() -> SocialFake
```

Replaces the providers in tests. [`redirect`](fn.redirect.md "fn laravel::auth::social::redirect") records the provider and sends the user to `https://social.fake/{provider}/authorize`, and [`user`](fn.user.md "fn laravel::auth::social::user") returns the user given to [`with`](struct.SocialFake.md#method.with "method laravel::auth::social::SocialFake::with"), without a session or credentials.

``` rust
use laravel::auth::social::{self, Provider, User};

let social = social::fake()
    .with(Provider::GITHUB, User::fake("1234").name("Taylor").verified_email("taylor@example.com"))
    .with("gitlab", User::fake("42"))
    .denied(Provider::GOOGLE);

// Visit the redirect and callback routes...

social.assert_redirected(Provider::GITHUB);
```

The fake replaces only registered providers, so a name that no provider is registered under still gets a `404`.

The fake stays active while you hold the handle. Every request and scope in the application shares it, but other applications don’t.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
