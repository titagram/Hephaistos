> Laravel Rust 0.1.4 · `laravel::auth::VerificationEmail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/struct.VerificationEmail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#213)

[laravel](../index.md)::[auth](index.md)

# Struct VerificationEmail 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#213)

``` rust
pub struct VerificationEmail {
    pub url: String,
}
```

The email that [`EmailVerification::send_link`](struct.EmailVerification.md#method.send_link "method laravel::auth::EmailVerification::send_link") queues. It shows a button that opens `url`, and says how long the link works.

Its view is `laravel::auth.verify-email`. To change it, copy the framework’s `resources/views/auth/verify-email.html` to `resources/views/vendor/laravel/auth/verify-email.html` and edit the copy.

<a id="fields"></a>

## Fields

<a id="structfield.url"></a>

[§](#structfield.url)`url: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The link that verifies the address, from [`EmailVerification::url`](struct.EmailVerification.md#method.url "method laravel::auth::EmailVerification::url").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-VerificationEmail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#212)

### `impl Clone for VerificationEmail`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#212)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-VerificationEmail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#212)

### `impl Debug for VerificationEmail`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#212)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Mailable-for-VerificationEmail"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#218)

### `impl Mailable for VerificationEmail`

<a id="method.build"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/verification.rs#219)

#### `fn build(&self) -> Result<Message>`

Build the message to send. [Read more](../mail/trait.Mailable.md#tymethod.build)
