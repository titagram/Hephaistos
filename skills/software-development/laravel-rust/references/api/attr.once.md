> Laravel Rust 0.1.4 · `laravel::once` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/attr.once.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#97)

[laravel](index.md)

# Attribute Macro once 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#97)

``` rust
#[once]
```

Remember an async function’s result for the rest of the [context](context/struct.Context.md "struct laravel::context::Context"), keyed by its arguments.

A request is one context, and so are a command and each [`Application::scope`](foundation/struct.Application.md#method.scope "method laravel::foundation::Application::scope"). The attribute applies [`once`](fn.once.md "fn laravel::once") to the whole function and keys it by its arguments, as [`once_for`](fn.once_for.md "fn laravel::once_for") does. Later calls with equal arguments get a clone of the first call’s result. Calls that run at the same time share one computation, even when one of them stops waiting. An error result is remembered too.

``` rust
/// The signed-in user's team, looked up at most once per request.
#[laravel::once]
pub async fn current_team() -> laravel::Result<Option<Team>> {
    Ok(laravel::resolve::<Teams>().await?.current().await)
}

/// A user by ID, looked up at most once per request for each ID.
#[laravel::once]
pub async fn find_user(id: u64) -> laravel::Result<Option<User>> {
    Ok(laravel::resolve::<Users>().await?.find(id).await)
}
```

The function’s arguments are its key, so they must be owned values that implement [`Hash`](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html "trait core::hash::Hash"), such as a `u64` or a `String`, and its result must be `Clone`. Return an `Arc` to avoid cloning large values. The function’s future must be `Send`. The attribute doesn’t support generic functions or methods that take `self`.

[ⓘ](attr.once.md)

``` rust
#[laravel::once]
async fn slug(title: &str) -> String {
    title.to_lowercase()
}
```
