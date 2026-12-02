> Laravel Rust 0.1.4 · `laravel::container::bind` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/container/attr.bind.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#87)

[laravel](../index.md)::[container](index.md)

# Attribute Macro bind 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#87)

``` rust
#[bind]
```

Registers a transient service, built anew on every resolution: an async function as its factory, or a struct built from its fields.

It takes the same functions, structs, and `as = dyn Trait` contracts as [`#[singleton]`](attr.singleton.md "attr laravel::container::singleton"). Each resolution runs in the context that asks for the service, so in a request the service may read the request’s [context values](../context/index.md "mod laravel::context"). A contract has the same lifetime as its service, so `#[bind(as = dyn Trait)]` builds the concrete service anew on each resolution.

``` rust
use laravel::container::bind;

pub struct TenantReports { tenant: Option<String> }

#[bind]
async fn tenant_reports() -> laravel::Result<TenantReports> {
    Ok(TenantReports { tenant: laravel::context::get("tenant") })
}
```

``` rust
use laravel::container::bind;

#[bind]
pub struct Report {
    rows: Vec<String>,
}
```
