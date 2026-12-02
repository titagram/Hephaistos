> Laravel Rust 0.1.4 · `laravel::feature::find` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/fn.find.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#141)

[laravel](../index.md)::[feature](index.md)

# Function find 

[Source](https://docs.rs/crate/laravel-rust-feature/0.1.4/source/src/feature/any.rs#141)

``` rust
pub fn find(name: &str) -> Option<AnyFlag>
```

Find the flag with this stored name, or return `None` if the application doesn’t define one.

``` rust
use laravel::feature;

if let Some(flag) = feature::find("maintenance_banner") {
    feature::deactivate(flag).await?;
}
```
