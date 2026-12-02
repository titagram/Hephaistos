> Laravel Rust 0.1.4 · `laravel::queue::LEASE` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/constant.LEASE.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#20)

[laravel](../index.md)::[queue](index.md)

# Constant LEASE 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/driver.rs#20)

``` rust
pub const LEASE: Duration;
```

How long a reservation lasts without being renewed. A job whose worker stopped renewing it is available to other workers once its reservation lapses.
