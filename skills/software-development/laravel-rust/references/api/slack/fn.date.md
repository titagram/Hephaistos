> Laravel Rust 0.1.4 · `laravel::slack::date` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/fn.date.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#131)

[laravel](../index.md)::[slack](index.md)

# Function date 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#131)

``` rust
pub fn date(timestamp: impl Into<Timestamp>) -> Markdown
```

Show a date and time in each reader’s own time zone, such as “Oct 30th at 4:05 PM”.

A client that can’t show the local time shows the time in UTC instead.
