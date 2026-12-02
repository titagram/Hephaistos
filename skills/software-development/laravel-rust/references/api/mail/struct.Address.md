> Laravel Rust 0.1.4 · `laravel::mail::Address` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/mail/struct.Address.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#28)

[laravel](../index.md)::[mail](index.md)

# Struct Address 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#28)

``` rust
pub struct Address { /* private fields */ }
```

An email address, with an optional display name.

Strings, `(email, name)` pairs, and your own types convert into addresses, so an application can send to its users directly:

``` rust
use laravel::mail::Address;

struct User { email: String, name: String }

impl From<&User> for Address {
    fn from(user: &User) -> Self {
        Address::new(&user.email).with_name(&user.name)
    }
}

let user = User { email: "taylor@laravel.com".into(), name: "Taylor Otwell".into() };

assert_eq!(Address::from(&user).to_string(), "Taylor Otwell <taylor@laravel.com>");
```

Laravel checks addresses when it renders an email, not when you create them.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#34)

### `impl Address`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#36)

#### `pub fn new(email: impl Into<String>) -> Address`

Creates an address without a display name.

<a id="method.with_name"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#46)

#### `pub fn with_name(self, name: impl Into<String>) -> Address`

Sets the display name shown alongside the address, as in `Taylor Otwell <taylor@laravel.com>`.

<a id="method.email"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#53)

#### `pub fn email(&self) -> &str`

Returns the email address itself, such as `taylor@laravel.com`.

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#59)

#### `pub fn name(&self) -> Option<&str>`

Returns the display name, or `None` when the address has none.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

### `impl Clone for Address`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

#### `fn clone(&self) -> Address`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

### `impl Debug for Address`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Address](struct.Address.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<Address, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Display-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#83)

### `impl Display for Address`

Formats the address as a header value, such as `Taylor Otwell <taylor@laravel.com>`.

The name is quoted when it contains punctuation. An address without a name formats as the bare email address.

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#84)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

### `impl Eq for Address`

<a id="impl-From%3C%26Address%3E-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#119)

### `impl From<&Address> for Address`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#120)

#### `fn from(address: &Address) -> Address`

Converts to this type from the input type.

<a id="impl-From%3C%26String%3E-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#113)

### `impl From<&String> for Address`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#114)

#### `fn from(email: &String) -> Address`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#101)

### `impl From<&str> for Address`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#102)

#### `fn from(email: &str) -> Address`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#125)

### impl\<E, N\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<[(E, N)](https://doc.rust-lang.org/nightly/std/primitive.tuple.html)\> for [Address](struct.Address.md)

where E: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>, N: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#126)

#### `fn from(_: (E, N)) -> Address`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#107)

### `impl From<String> for Address`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#108)

#### `fn from(email: String) -> Address`

Converts to this type from the input type.

<a id="impl-Hash-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

### `impl Hash for Address`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

### `impl PartialEq for Address`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

#### `fn eq(&self, other: &Address) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

### `impl Serialize for Address`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Address"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/mail/address.rs#27)

### `impl StructuralPartialEq for Address`
