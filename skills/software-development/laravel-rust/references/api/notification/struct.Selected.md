> Laravel Rust 0.1.4 · `laravel::notification::Selected` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/struct.Selected.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#435)

[laravel](../index.md)::[notification](index.md)

# Struct Selected 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#435)

``` rust
pub struct Selected<T, N> { /* private fields */ }
```

The channels that one notifiable receives, as [`Notification::channels`](trait.Notification.md#method.channels "method laravel::notification::Notification::channels") picks them.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#440)

### impl\<T, N\> [Selected](struct.Selected.md)\<T, N\>

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#451)

#### `pub fn add<C>(&mut self, channel: C) -> &mut Selected<T, N>`

where C: [Delivers](trait.Delivers.md)\<T, N\> + [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

Add a channel that the notifiable receives, as in `channels.add(Sms)`.

Adding a channel twice still sends it once.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#465)

### impl\<T, N\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Selected](struct.Selected.md)\<T, N\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/notification.rs#466)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
