> Laravel Rust 0.1.4 · `laravel::notification::Notifiables` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/notification/trait.Notifiables.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#27)

[laravel](../index.md)::[notification](index.md)

# Trait Notifiables 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#27)

``` rust
pub trait Notifiables<'a, N> {
    // Required method
    fn into_notifiables(self) -> Vec<&'a N>;
}
```

One or more notifiables.

This may be a reference to one notifiable, a slice or `Vec` of notifiables, a `Vec` of references, an `Authenticated` user, or a loaded relationship.

``` rust
use laravel::auth::Authenticated;
use laravel::mail::{Address, Message};
use laravel::notification::{self, Mail, Notification, ReceivesMail, ToMail};

notification::to(&user).send(Deployed).await?;
notification::to(&team).send(Deployed).await?;
notification::to(&team[1..]).send(Deployed).await?;
notification::to(team.iter().filter(|user| user.admin).collect::<Vec<_>>()).send(Deployed).await?;
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_notifiables"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#29)

#### `fn into_notifiables(self) -> Vec<&'a N>`

The notifiables, in order.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#32)

### impl\<'a, N\> [Notifiables](trait.Notifiables.md)\<'a, N\> for [&amp;'a N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

<a id="method.into_notifiables"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#33)

#### `fn into_notifiables(self) -> Vec<&'a N>`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#44)

### impl\<'a, N\> [Notifiables](trait.Notifiables.md)\<'a, N\> for &'a [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<N\>

<a id="method.into_notifiables-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#45)

#### `fn into_notifiables(self) -> Vec<&'a N>`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#38)

### impl\<'a, N\> [Notifiables](trait.Notifiables.md)\<'a, N\> for &'a [[N]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

<a id="method.into_notifiables-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#39)

#### `fn into_notifiables(self) -> Vec<&'a N>`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#50)

### impl\<'a, N\> [Notifiables](trait.Notifiables.md)\<'a, N\> for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[&amp;'a N](https://doc.rust-lang.org/nightly/std/primitive.reference.html)\>

<a id="method.into_notifiables-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/notification.rs#51)

#### `fn into_notifiables(self) -> Vec<&'a N>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#163)

### impl\<'a, N, J\> [Notifiables](trait.Notifiables.md)\<'a, N\> for &'a [Joined](../model/struct.Joined.md)\<N, J\>

Converts a joined model into notifiables through the related model.

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#861)

### impl\<'a, N\> [Notifiables](trait.Notifiables.md)\<'a, N\> for &'a [Authenticated](../auth/struct.Authenticated.md)\<N\>

Converts an [`Authenticated`](../auth/struct.Authenticated.md "struct laravel::prelude::Authenticated") user into notifiables through the inner user, so that a handler can write `notification::to(&user)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1114)

### impl\<'a, T, J\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [BelongsToMany](../model/struct.BelongsToMany.md)\<T, J\>

where J: JoinItem\<T\>, &'a \<J as JoinItem\<T\>\>::Item: [Notifiables](trait.Notifiables.md)\<'a, T\>,

Converts the loaded models into notifiables, so callers can write `notification::to(&team.members)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1133)

### impl\<'a, T, J\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [MorphToMany](../model/struct.MorphToMany.md)\<T, J\>

where J: JoinItem\<T\>, &'a \<J as JoinItem\<T\>\>::Item: [Notifiables](trait.Notifiables.md)\<'a, T\>,

Converts the loaded models into notifiables, so callers can write `notification::to(&team.members)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1169)

### impl\<'a, T, J\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [MorphedByMany](../model/struct.MorphedByMany.md)\<T, J\>

where J: JoinItem\<T\>, &'a \<J as JoinItem\<T\>\>::Item: [Notifiables](trait.Notifiables.md)\<'a, T\>,

Converts the loaded models into notifiables, so callers can write `notification::to(&team.members)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#824)

### impl\<'a, T\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [BelongsTo](../model/struct.BelongsTo.md)\<T\>

Converts the loaded model into notifiables, so callers can write `notification::to(&invoice.user)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1040)

### impl\<'a, T\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [HasMany](../model/struct.HasMany.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Notifiables](trait.Notifiables.md)\<'a, T\>,

Converts the loaded models into notifiables, so callers can write `notification::to(&team.members)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<'a, T\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [HasManyThrough](../model/struct.HasManyThrough.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Notifiables](trait.Notifiables.md)\<'a, T\>,

Converts the loaded models into notifiables, so callers can write `notification::to(&team.members)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#869)

### impl\<'a, T\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [HasOne](../model/struct.HasOne.md)\<T\>

Converts the loaded model into notifiables, so callers can write `notification::to(&invoice.user)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#891)

### impl\<'a, T\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [HasOneThrough](../model/struct.HasOneThrough.md)\<T\>

Converts the loaded model into notifiables, so callers can write `notification::to(&invoice.user)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1078)

### impl\<'a, T\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [MorphMany](../model/struct.MorphMany.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Notifiables](trait.Notifiables.md)\<'a, T\>,

Converts the loaded models into notifiables, so callers can write `notification::to(&team.members)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<'a, T\> [Notifiables](trait.Notifiables.md)\<'a, T\> for &'a [MorphOne](../model/struct.MorphOne.md)\<T\>

Converts the loaded model into notifiables, so callers can write `notification::to(&invoice.user)`.
