> Laravel Rust 0.1.4 · `laravel::slack::link` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/fn.link.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#123)

[laravel](../index.md)::[slack](index.md)

# Function link 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#123)

``` rust
pub fn link(url: &str, label: impl IntoMarkdown) -> Markdown
```

Link to a URL with a label, as in `slack::link(url, "View invoice")`.

Laravel escapes the label unless it’s [`Markdown`](struct.Markdown.md "struct laravel::slack::Markdown").
