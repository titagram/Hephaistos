> Laravel Rust 0.1.4 · `laravel::notification::Mail` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.Mail.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#117)

[laravel](../index.md)::[notification](index.md)

# Struct Mail 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#117)

``` rust
pub struct Mail;
```

The email channel.

A notification that lists this channel implements [`ToMail`](trait.ToMail.md "trait laravel::notification::ToMail"), and its notifiables implement [`ReceivesMail`](trait.ReceivesMail.md "trait laravel::notification::ReceivesMail").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Mail"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#116)

### `impl Clone for Mail`

<a id="method.clone"></a>



#### `fn clone(&self) -> Mail`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Mail"></a>



### `impl Copy for Mail`

<a id="impl-Debug-for-Mail"></a>



### `impl Debug for Mail`

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#421)

### impl\<T, N\> [Delivers](trait.Delivers.md)\<T, N\> for [Mail](struct.Mail.md)

where T: [ToMail](trait.ToMail.md)\<N\>, N: [ReceivesMail](trait.ReceivesMail.md),
