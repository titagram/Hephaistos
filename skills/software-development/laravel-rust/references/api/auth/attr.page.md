> Laravel Rust 0.1.4 · `laravel::auth::page` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/attr.page.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#33)

[laravel](../index.md)::[auth](index.md)

# Attribute Macro page 

[Source](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#33)

``` rust
#[page]
```

Marks a handler as a page that authentication sends users to.

- `#[laravel::auth::page(login)]`: the login page, where [`Authenticate`](struct.Authenticate.md "struct laravel::auth::Authenticate") sends guests. Without it, guests get a `401`.
- `#[laravel::auth::page(reset_password)]`: the page that \[`Passwords::send_reset_link`\] links to. Its route needs a `{token}` parameter, and the link puts the email in the query string.
- `#[laravel::auth::page(home)]`: where [`RedirectIfAuthenticated`](struct.RedirectIfAuthenticated.md "struct laravel::auth::RedirectIfAuthenticated") sends logged-in users, usually their dashboard. Without it, they go to `/`.
- `#[laravel::auth::page(verification_notice)]`: where [`RequireVerifiedEmail`](struct.RequireVerifiedEmail.md "struct laravel::auth::RequireVerifiedEmail") sends users who haven’t verified their email. Without it, they get a `403`.
- `#[laravel::auth::page(verify_email)]`: the handler that \[`EmailVerification::send_link`\] links to, which verifies the email. Its route needs `{id}` and `{hash}` parameters.

``` rust
#[laravel::auth::page(login)]
async fn show_login() -> &'static str {
    "Log in"
}
```

The attribute doesn’t change the function, so route the handler as usual. Laravel finds marked handlers in the application’s `app` library crate, and [`AuthConfig::discover`](struct.AuthConfig.md#method.discover "method laravel::auth::AuthConfig::discover") adds other crates.

The application fails to start when two handlers are marked as the same page. It also refuses to serve requests, including test requests, in these cases:

- No route uses a marked handler.
- A page’s route lacks a parameter that its links fill.
- A verification page is marked, but the session guard’s user type doesn’t derive [`MustVerifyEmail`](trait.MustVerifyEmail.md "trait laravel::auth::MustVerifyEmail").
- The user type derives `MustVerifyEmail`, but no handler is marked as the `verify_email` page.

Console commands still run in these cases.
