> Laravel Rust 0.1.4 · `laravel::auth::ResetPasswordEmail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.ResetPasswordEmail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#303)

[laravel](../index.md)::[auth](index.md)

# Struct ResetPasswordEmail 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#303)

``` rust
pub struct ResetPasswordEmail {
    pub url: String,
    pub token: String,
}
```

The email that [`Passwords::send_reset_link`](struct.Passwords.md#method.send_reset_link "method laravel::auth::Passwords::send_reset_link") queues. It shows a button that opens `url`, and says how long the link works.

Its view is `laravel::auth.reset-password`. To change it, copy the framework’s `resources/views/auth/reset-password.html` to `resources/views/vendor/laravel/auth/reset-password.html` and edit the copy. To send it with a link of your own, use it in [`Passwords::send_reset_link_with`](struct.Passwords.md#method.send_reset_link_with "method laravel::auth::Passwords::send_reset_link_with").

<a id="fields"></a>

## Fields

<a id="structfield.url"></a>

[§](#structfield.url)`url: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The link to the reset page, with the token and the email in it.

<a id="structfield.token"></a>

[§](#structfield.token)`token: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The single-use reset token embedded in [`url`](#structfield.url "field laravel::auth::ResetPasswordEmail::url").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-ResetPasswordEmail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#302)

### `impl Clone for ResetPasswordEmail`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#302)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-ResetPasswordEmail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#302)

### `impl Debug for ResetPasswordEmail`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#302)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Mailable-for-ResetPasswordEmail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#310)

### `impl Mailable for ResetPasswordEmail`

<a id="method.build"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/passwords.rs#311)

#### `fn build(&self) -> Result<Message>`

Build the message to send. [Read more](../mail/trait.Mailable.md#tymethod.build)
