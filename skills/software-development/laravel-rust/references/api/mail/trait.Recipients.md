> Laravel Rust 0.1.4 · `laravel::mail::Recipients` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/trait.Recipients.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#151)

[laravel](../index.md)::[mail](index.md)

# Trait Recipients 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#151)

``` rust
pub trait Recipients {
    // Required method
    fn into_addresses(self) -> Vec<Address>;
}
```

One or more recipients of an email.

Recipients may be anything that converts into an [`Address`](struct.Address.md "struct laravel::mail::Address"), an array, `Vec`, or slice of such values, or an `Authenticated` user whose type converts into an address.

``` rust
use laravel::mail::{self, Address, Message};

let message = || Message::new().subject("Hello").text("Hi!");

mail::to(&user).send(message()).await?;
mail::to("taylor@laravel.com").send(message()).await?;
mail::to(("taylor@laravel.com", "Taylor Otwell")).send(message()).await?;
mail::to(["taylor@laravel.com", "james@laravel.com"]).send(message()).await?;
mail::to(&team).send(message()).await?;
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.into_addresses"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#153)

#### `fn into_addresses(self) -> Vec<Address>`

Returns the recipients’ addresses.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Recipients-for-%26Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#183)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

<a id="method.into_addresses"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#187)

#### `fn into_addresses(self) -> Vec<Address>`

<a id="impl-Recipients-for-%26%5BT%5D"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#174)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [[T]](https://doc.rust-lang.org/nightly/std/primitive.slice.html)

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

<a id="method.into_addresses-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#178)

#### `fn into_addresses(self) -> Vec<Address>`

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#168)

### impl\<T, const N: [usize](https://doc.rust-lang.org/nightly/std/primitive.usize.html)\> [Recipients](trait.Recipients.md) for [[T; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

<a id="method.into_addresses-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#169)

#### `fn into_addresses(self) -> Vec<Address>`

<a id="impl-Recipients-for-Vec%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#162)

### impl\<T\> [Recipients](trait.Recipients.md) for [Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

<a id="method.into_addresses-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#163)

#### `fn into_addresses(self) -> Vec<Address>`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#153)

### impl\<'a, N, J\> [Recipients](trait.Recipients.md) for &'a [Joined](../model/struct.Joined.md)\<N, J\>

where [&amp;'a N](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

Converts a joined model into mail recipients through the model’s own `Address` conversion.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1114)

### impl\<'a, T, J\> [Recipients](trait.Recipients.md) for &'a [BelongsToMany](../model/struct.BelongsToMany.md)\<T, J\>

where J: JoinItem\<T\>, &'a \<J as JoinItem\<T\>\>::Item: [Recipients](trait.Recipients.md),

Converts the loaded models into mail recipients through each model’s own `Address` conversion, so callers can write `mail::to(&team.members)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1133)

### impl\<'a, T, J\> [Recipients](trait.Recipients.md) for &'a [MorphToMany](../model/struct.MorphToMany.md)\<T, J\>

where J: JoinItem\<T\>, &'a \<J as JoinItem\<T\>\>::Item: [Recipients](trait.Recipients.md),

Converts the loaded models into mail recipients through each model’s own `Address` conversion, so callers can write `mail::to(&team.members)`.

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1169)

### impl\<'a, T, J\> [Recipients](trait.Recipients.md) for &'a [MorphedByMany](../model/struct.MorphedByMany.md)\<T, J\>

where J: JoinItem\<T\>, &'a \<J as JoinItem\<T\>\>::Item: [Recipients](trait.Recipients.md),

Converts the loaded models into mail recipients through each model’s own `Address` conversion, so callers can write `mail::to(&team.members)`.

<a id="impl-Recipients-for-%26BelongsTo%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#824)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [BelongsTo](../model/struct.BelongsTo.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

Converts the loaded model into mail recipients through the model’s own `Address` conversion, so callers can write `mail::to(&order.user)`.

<a id="impl-Recipients-for-%26HasMany%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1040)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [HasMany](../model/struct.HasMany.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Recipients](trait.Recipients.md),

Converts the loaded models into mail recipients through each model’s own `Address` conversion, so callers can write `mail::to(&team.members)`.

<a id="impl-Recipients-for-%26HasManyThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#952)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [HasManyThrough](../model/struct.HasManyThrough.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Recipients](trait.Recipients.md),

Converts the loaded models into mail recipients through each model’s own `Address` conversion, so callers can write `mail::to(&team.members)`.

<a id="impl-Recipients-for-%26HasOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#869)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [HasOne](../model/struct.HasOne.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

Converts the loaded model into mail recipients through the model’s own `Address` conversion, so callers can write `mail::to(&order.user)`.

<a id="impl-Recipients-for-%26HasOneThrough%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#891)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [HasOneThrough](../model/struct.HasOneThrough.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

Converts the loaded model into mail recipients through the model’s own `Address` conversion, so callers can write `mail::to(&order.user)`.

<a id="impl-Recipients-for-%26MorphMany%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#1078)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [MorphMany](../model/struct.MorphMany.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Recipients](trait.Recipients.md),

Converts the loaded models into mail recipients through each model’s own `Address` conversion, so callers can write `mail::to(&team.members)`.

<a id="impl-Recipients-for-%26MorphOne%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/loaded.rs#881)

### impl\<'a, T\> [Recipients](trait.Recipients.md) for &'a [MorphOne](../model/struct.MorphOne.md)\<T\>

where [&amp;'a T](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

Converts the loaded model into mail recipients through the model’s own `Address` conversion, so callers can write `mail::to(&order.user)`.

<a id="impl-Recipients-for-%26Authenticated%3CU%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/auth/guard.rs#850)

### impl\<'a, U\> [Recipients](trait.Recipients.md) for &'a [Authenticated](../auth/struct.Authenticated.md)\<U\>

where [&amp;'a U](https://doc.rust-lang.org/nightly/std/primitive.reference.html): [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,

Converts an [`Authenticated`](../auth/struct.Authenticated.md "struct laravel::prelude::Authenticated") user into mail recipients through the user type’s own conversion, so that a handler can write `mail::to(&user)`.

<a id="impl-Recipients-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#156)

### impl\<T\> [Recipients](trait.Recipients.md) for T

where T: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Address](struct.Address.md)\>,
