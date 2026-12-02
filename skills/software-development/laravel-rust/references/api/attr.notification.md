> Laravel Rust 0.1.4 · `laravel::notification` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/attr.notification.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#54)

[laravel](index.md)

# Attribute Macro notification 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#54)

``` rust
#[notification]
```

Make a notification from the `impl` block that holds its `mail` and `sms` methods.

Importing `laravel::notification` brings in both this attribute and the module. The [`notification`](notification/index.md "mod laravel::notification") module documents the methods a notification may define.
