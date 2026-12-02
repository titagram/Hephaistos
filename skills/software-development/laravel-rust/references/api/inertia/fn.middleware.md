> Laravel Rust 0.1.4 · `laravel::inertia::middleware` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/fn.middleware.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#154)

[laravel](../index.md)::[inertia](index.md)

# Function middleware 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/inertia/mod.rs#154)

``` rust
pub const fn middleware<M>(middleware: M) -> Adapter<M>where
    M: Middleware,
```

Adapts an Inertia [`Middleware`](trait.Middleware.md "trait laravel::inertia::Middleware") into middleware for a group, as [`layer`](../http/fn.layer.md "fn laravel::http::layer") adapts a tower layer:

``` rust
web.append(inertia::middleware(HandleInertiaRequests));
```

The group still identifies the middleware by its own type, so `web.remove::<HandleInertiaRequests>()` finds it, and `route:list` lists it as `HandleInertiaRequests`.
