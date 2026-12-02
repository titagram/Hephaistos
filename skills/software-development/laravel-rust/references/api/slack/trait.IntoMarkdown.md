> Laravel Rust 0.1.4 · `laravel::slack::IntoMarkdown` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/trait.IntoMarkdown.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#49)

[laravel](../index.md)::[slack](index.md)

# Trait IntoMarkdown 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#49)

``` rust
pub trait IntoMarkdown {
    // Required method
    fn into_markdown(self) -> Markdown;
}
```

A value that becomes Slack markdown.

[`Markdown`](struct.Markdown.md "struct laravel::slack::Markdown") stays as it is. Any other type that implements [`Display`](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html "trait core::fmt::Display") has its `&`, `<`, and `>` characters escaped.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#51)

#### `fn into_markdown(self) -> Markdown`

The value as Slack markdown.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-IntoMarkdown-for-%26Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#76)

### `impl IntoMarkdown for &Markdown`

<a id="impl-IntoMarkdown-for-Markdown"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#66)

### `impl IntoMarkdown for Markdown`

<a id="impl-IntoMarkdown-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/text.rs#86)

### impl\<T\> [IntoMarkdown](trait.IntoMarkdown.md) for T

where T: [Display](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html),
