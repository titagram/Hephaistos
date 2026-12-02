> Laravel Rust 0.1.4 · `laravel::slack::Installation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/slack/struct.Installation.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#18)

[laravel](../index.md)::[slack](index.md)

# Struct Installation 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#18)

``` rust
pub struct Installation {
    pub bot_token: String,
    pub bot_user_id: String,
    pub team_id: String,
    pub team_name: String,
    pub scopes: Vec<String>,
    pub webhook: Option<Webhook>,
}
```

The OAuth credentials and workspace details returned by [`install`](fn.install.md "fn laravel::slack::install") after a workspace adds your Slack app.

The `Debug` output never includes `bot_token`.

<a id="fields"></a>

## Fields

<a id="structfield.bot_token"></a>

[§](#structfield.bot_token)`bot_token: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The bot token that authorizes API calls to the workspace. Pass it to [`Route::token`](struct.Route.md#method.token "method laravel::slack::Route::token") and store it encrypted at rest.

<a id="structfield.bot_user_id"></a>

[§](#structfield.bot_user_id)`bot_user_id: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

Your app’s bot user ID in the workspace.

<a id="structfield.team_id"></a>

[§](#structfield.team_id)`team_id: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The Slack ID of the workspace that installed the app.

<a id="structfield.team_name"></a>

[§](#structfield.team_name)`team_name: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The display name of the workspace.

<a id="structfield.scopes"></a>

[§](#structfield.scopes)`scopes: `[<code>Vec</code>](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The OAuth scopes granted to `bot_token`, such as `"chat:write"`.

<a id="structfield.webhook"></a>

[§](#structfield.webhook)`webhook: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>Webhook</code>](struct.Webhook.md)`>`

The incoming webhook created on Slack’s consent screen when the app requested the `incoming-webhook` scope.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Installation"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#17)

### `impl Clone for Installation`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#17)

#### `fn clone(&self) -> Installation`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Installation"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#35)

### `impl Debug for Installation`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#36)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Installation"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#17)

### `impl Eq for Installation`

<a id="impl-PartialEq-for-Installation"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#17)

### `impl PartialEq for Installation`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#17)

#### `fn eq(&self, other: &Installation) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Installation"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/slack/install.rs#17)

### `impl StructuralPartialEq for Installation`
