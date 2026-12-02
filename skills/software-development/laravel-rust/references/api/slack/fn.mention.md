> Laravel Rust 0.1.4 · `laravel::slack::mention` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/fn.mention.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#115)

[laravel](../index.md)::[slack](index.md)

# Function mention 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#115)

``` rust
pub fn mention(user_id: &str) -> Markdown
```

Mention a Slack user by their ID, as in `slack::mention("U0123ABC")`.

Slack notifies the user that the message mentions.
