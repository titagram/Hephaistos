> Laravel Rust 0.1.4 · `laravel::config::config` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/fn.config.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#167)

[laravel](../index.md)::[config](index.md)

# Function config 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#167)

``` rust
pub fn config() -> Arc<Config> ⓘ
```

Returns the application’s configuration, from anywhere in the application.

``` rust
let name = &laravel::config().app.name;
let lifetime = laravel::config().session.lifetime;
```

Read your application’s own sections with [`section`](struct.Config.md#method.section "method laravel::config::Config::section"), as in `laravel::config().section::<Services>()`. The `section` method returns the framework’s sections too, so `section::<App>()` returns the same value as `.app`. Every caller shares one configuration, so `config` only clones an `Arc`.

<a id="panics"></a>

## [§](#panics)Panics

Panics when called outside the application’s context. While the application is being configured, service providers read the configuration with `app.config()` instead.
