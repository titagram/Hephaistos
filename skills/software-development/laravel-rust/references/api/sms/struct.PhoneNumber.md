> Laravel Rust 0.1.4 · `laravel::sms::PhoneNumber` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/sms/struct.PhoneNumber.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#23)

[laravel](../index.md)::[sms](index.md)

# Struct PhoneNumber 

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#23)

``` rust
pub struct PhoneNumber(/* private fields */);
```

A phone number in E.164 form, such as `+15555550123`.

Creating a `PhoneNumber` never fails. A send checks the number, so a send to an invalid number fails before any sender runs. The check allows spaces, dashes, dots, and parentheses and removes them, so `+1 (555) 555-0123` becomes `+15555550123`.

A number needs its leading `+` and country code, because a national number such as `555-0123` could belong to any country. The `+` must be followed by 7 to 15 digits, and the first digit can’t be `0`.

``` rust
use laravel::sms::PhoneNumber;

let number = PhoneNumber::new("+1 (555) 555-0123");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#25)

### `impl PhoneNumber`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#29)

#### `pub fn new(number: impl Into<String>) -> PhoneNumber`

Wrap a phone number without checking it.

A send checks the number.

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#37)

#### `pub fn as_str(&self) -> &str`

The number as it was given.

On a sent [`Sms`](struct.Sms.md "struct laravel::sms::Sms"), the number is in E.164 form.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

### `impl Clone for PhoneNumber`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

#### `fn clone(&self) -> PhoneNumber`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

### `impl Debug for PhoneNumber`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#63)

### `impl Display for PhoneNumber`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#64)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

### `impl Eq for PhoneNumber`

<a id="impl-From%3C%26PhoneNumber%3E-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#87)

### `impl From<&PhoneNumber> for PhoneNumber`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#88)

#### `fn from(number: &PhoneNumber) -> PhoneNumber`

Converts to this type from the input type.

<a id="impl-From%3C%26String%3E-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#81)

### `impl From<&String> for PhoneNumber`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#82)

#### `fn from(number: &String) -> PhoneNumber`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#69)

### `impl From<&str> for PhoneNumber`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#70)

#### `fn from(number: &str) -> PhoneNumber`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#75)

### `impl From<String> for PhoneNumber`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#76)

#### `fn from(number: String) -> PhoneNumber`

Converts to this type from the input type.

<a id="impl-Hash-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

### `impl Hash for PhoneNumber`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

### `impl PartialEq for PhoneNumber`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

#### `fn eq(&self, other: &PhoneNumber) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialEq%3C%26str%3E-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#99)

### `impl PartialEq<&str> for PhoneNumber`

<a id="method.eq-1"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#100)

#### `fn eq(&self, other: &&str) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne-1"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialEq%3Cstr%3E-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#93)

### `impl PartialEq<str> for PhoneNumber`

<a id="method.eq-2"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#94)

#### `fn eq(&self, other: &str) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne-2"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-PhoneNumber"></a>

[Source](https://docs.rs/crate/laravel-rust-notifications/0.1.4/source/src/sms/message.rs#22)

### `impl StructuralPartialEq for PhoneNumber`
