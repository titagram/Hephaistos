> Laravel Rust 0.1.4 · `laravel::auth::social::provider` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/fn.provider.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#324)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Function provider 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#324)

``` rust
pub fn provider(provider: impl Into<Provider>) -> PendingRedirect
```

Starts a redirect to the provider with more scopes or authorization parameters.

``` rust
use laravel::auth::social::{self, Provider};

social::provider(Provider::GITHUB)
    .scopes(["repo"])
    .with([("allow_signup", "false")])
    .redirect()?;
```
