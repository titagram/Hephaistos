> Laravel Rust 0.1.4 · `laravel::slack::markdown` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/macro.markdown.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#74)

[laravel](../index.md)::[slack](index.md)

# Macro markdown 

[Source](https://docs.rs/crate/laravel-rust-queue-macros/0.1.4/source/src/lib.rs#74)

``` rust
markdown!() { /* proc-macro */ }
```

Format Slack markdown like [`format!`](https://doc.rust-lang.org/nightly/alloc/macro.format.html "macro alloc::format"), escaping each argument unless it’s [`Markdown`](struct.Markdown.md "struct laravel::slack::Markdown").

``` rust
use laravel::slack;

let name = "<!channel>";
let text = slack::markdown!("*{name}* replied to {}", slack::mention("U0123ABC"));

assert_eq!(text.as_str(), "*&lt;!channel&gt;* replied to <@U0123ABC>");
```

The format string is markdown you write, so Laravel doesn’t escape it. Laravel escapes each argument, including arguments named inside the braces, after the argument’s format spec applies. For example, `{name:>8}` pads `<b>` to eight characters and then escapes it.
