> Laravel Rust 0.1.4 · `laravel::console::escape_markup` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/fn.escape_markup.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/markup.rs#18)

[laravel](../index.md)::[console](index.md)

# Function escape_markup 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/markup.rs#18)

``` rust
pub fn escape_markup(text: impl AsRef<str>) -> String
```

Escape literal text for interpolation into [`Console::markup`](struct.Console.md#method.markup "method laravel::console::Console::markup").

Escapes backslashes and `<`, and removes terminal escape sequences and control characters other than newlines and tabs, so untrusted text can’t add styling.

``` rust
use laravel::console::escape_markup;

console.markup(format!("<fg=sky-400>Hello, {}.</>", escape_markup(name)));
```
