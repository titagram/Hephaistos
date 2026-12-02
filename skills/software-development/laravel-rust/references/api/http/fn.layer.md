> Laravel Rust 0.1.4 · `laravel::http::layer` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/fn.layer.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#609)

[laravel](../index.md)::[http](index.md)

# Function layer 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/middleware/pipeline.rs#609)

``` rust
pub const fn layer<L>(layer: L) -> Layer<L>
```

Use a tower layer, such as `tower_http::compression::CompressionLayer`, as middleware.

The layer’s service must not fail, so its error type must be `Infallible`, as it is for the layers in `tower_http`.

``` rust
use laravel::http::layer;
use laravel::routing::Router;
use tower_http::cors::CorsLayer;

fn routes(route: &mut Router) {
    route.get("/status", || async { "Up" }).middleware(layer(CorsLayer::permissive()));
}
```
