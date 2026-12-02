> Laravel Rust 0.1.4 · `laravel::auth::MustVerifyEmail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/derive.MustVerifyEmail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#28)

[laravel](../index.md)::[auth](index.md)

# Derive Macro MustVerifyEmail 

[Source](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#28)

``` rust
#[derive(MustVerifyEmail)]
{
    // Attributes available to this derive:
    #[auth]
}
```

Derives [`MustVerifyEmail`](trait.MustVerifyEmail.md "trait laravel::auth::MustVerifyEmail") from a user’s `email` and `email_verified_at` fields. The trait’s docs describe the field types and `#[auth(..)]` markers.
