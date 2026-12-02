> Laravel Rust 0.1.4 · `laravel::routing::debug_handler` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/attr.debug_handler.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#68)

[laravel](../index.md)::[routing](index.md)

# Attribute Macro debug_handler 

[Source](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#68)

``` rust
#[debug_handler]
```

Check a handler’s arguments, return type, and future one at a time. When a function can’t handle requests, the compiler then points at the part that’s wrong.

The checks compile but never run, so the attribute adds no runtime cost.

``` rust
use laravel::routing::debug_handler;
use laravel::session::Session;

#[debug_handler]
async fn show(session: Session) -> String {
    session.get::<String>("name").unwrap_or_default()
}
```

An argument that reads the request body must come last, so this handler doesn’t compile, and the error points at `Valid<NewPost>`:

[ⓘ](attr.debug_handler.md)

``` rust
#[debug_handler]
async fn store(Valid(post): Valid<NewPost>, session: Session) -> String {
    post.title
}
```
