> Laravel Rust 0.1.4 · `laravel::notification::Sms` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.Sms.html)

[laravel](../index.md)::[notification](index.md)

# Struct Sms 



``` rust
pub struct Sms;
```

The text message channel.

A notification that lists this channel implements [`ToSms`](trait.ToSms.md "trait laravel::notification::ToSms"), and its notifiables implement [`ReceivesSms`](trait.ReceivesSms.md "trait laravel::notification::ReceivesSms").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sms"></a>



### `impl Clone for Sms`

<a id="method.clone"></a>



#### `fn clone(&self) -> Sms`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Sms"></a>



### `impl Copy for Sms`

<a id="impl-Debug-for-Sms"></a>



### `impl Debug for Sms`

<a id="method.fmt"></a>



#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#423)

### impl\<T, N\> [Delivers](trait.Delivers.md)\<T, N\> for [Sms](struct.Sms.md)

where T: [ToSms](trait.ToSms.md)\<N\>, N: [ReceivesSms](trait.ReceivesSms.md),
