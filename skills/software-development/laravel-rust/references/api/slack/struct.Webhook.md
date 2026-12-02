> Laravel Rust 0.1.4 · `laravel::slack::Webhook` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Webhook.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#52)

[laravel](../index.md)::[slack](index.md)

# Struct Webhook 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#52)

``` rust
pub struct Webhook {
    pub channel_id: String,
    pub channel: String,
    pub url: String,
}
```

An incoming webhook created during a Slack OAuth installation.

The `Debug` output never includes `url`.

<a id="fields"></a>

## Fields

<a id="structfield.channel_id"></a>

[§](#structfield.channel_id)`channel_id: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The Slack channel ID, such as `"C0123ABCDEF"`.

<a id="structfield.channel"></a>

[§](#structfield.channel)`channel: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The channel name, such as `"#deploys"`.

<a id="structfield.url"></a>

[§](#structfield.url)`url: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The URL that posts messages directly to the channel without a bot token.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Webhook"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#51)

### `impl Clone for Webhook`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#51)

#### `fn clone(&self) -> Webhook`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Webhook"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#61)

### `impl Debug for Webhook`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#62)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Webhook"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#51)

### `impl Eq for Webhook`

<a id="impl-PartialEq-for-Webhook"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#51)

### `impl PartialEq for Webhook`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#51)

#### `fn eq(&self, other: &Webhook) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Webhook"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#51)

### `impl StructuralPartialEq for Webhook`
