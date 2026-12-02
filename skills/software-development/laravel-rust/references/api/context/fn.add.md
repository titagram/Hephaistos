> Laravel Rust 0.1.4 · `laravel::context::add` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/fn.add.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#45)

[laravel](../index.md)::[context](index.md)

# Function add 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/values.rs#45)

``` rust
pub fn add(key: &str, value: impl Serialize)
```

Adds a value to the current context, such as the user or tenant that a request is for.

Every log line written in the context from then on carries the value, including the report of an error that fails the request. Adding a key again replaces its value.

``` rust
use laravel::http::{Middleware, Next, Request, Response};

struct IdentifyTenant;

impl Middleware for IdentifyTenant {
    async fn handle(&self, request: Request, next: Next) -> laravel::Result<Response> {
        laravel::context::add("tenant", tenant_of(&request));

        Ok(next.run(request).await)
    }
}
```

If the value can’t be serialized as JSON, `add` logs an error and leaves the context unchanged.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside the application.
