> Laravel Rust 0.1.4 · `laravel::view::share` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/fn.share.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#487)

[laravel](../index.md)::[view](index.md)

# Function share 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#487)

``` rust
pub fn share(name: &str, value: impl Serialize)
```

Shares a value with every view rendered for the current request, such as the signed-in user from a middleware. A view’s own data takes precedence when names match.

To share a value with every view of every request, use [`ViewConfig::share`](struct.ViewConfig.md#method.share "method laravel::view::ViewConfig::share"). Rendering a view reports any shared value that can’t be serialized.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application.
