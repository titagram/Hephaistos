> Laravel Rust 0.1.4 · `laravel::head::render` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/fn.render.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#500)

[laravel](../index.md)::[head](index.md)

# Function render 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#500)

``` rust
pub fn render() -> Result<Html, Error>
```

Renders the current head as HTML tags, for a template engine of your own. MiniJinja views call it as `{{ head() }}`. Outside of a request, it renders the defaults without a canonical link.

<a id="errors"></a>

## [§](#errors)Errors

Fails in debug mode when a JSON-LD schema is invalid. Outside debug mode, `render` logs a warning and leaves the schema out.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside of the application. See [`Context`](../context/struct.Context.md "struct laravel::context::Context").
