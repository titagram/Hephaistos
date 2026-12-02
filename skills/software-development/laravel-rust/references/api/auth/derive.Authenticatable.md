> Laravel Rust 0.1.4 · `laravel::auth::Authenticatable` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/derive.Authenticatable.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#23)

[laravel](../index.md)::[auth](index.md)

# Derive Macro Authenticatable 

[Source](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#23)

``` rust
#[derive(Authenticatable)]
{
    // Attributes available to this derive:
    #[auth]
}
```

Derives [`Authenticatable`](trait.Authenticatable.md "trait laravel::auth::Authenticatable") from a user’s `id`, `password`, and `remember_token` fields. The trait’s docs describe the field types and `#[auth(..)]` markers.
