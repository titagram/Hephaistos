> Laravel Rust 0.1.4 · `laravel::auth::social::Provider` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/auth/social/struct.Provider.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#84)

[laravel](../../index.md)::[auth](../index.md)::[social](index.md)

# Struct Provider 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#84)

``` rust
pub struct Provider(/* private fields */);
```

The name of a provider that users can log in with, such as `google` or `gitlab`.

Laravel registers [`GOOGLE`](#associatedconstant.GOOGLE "associated constant laravel::auth::social::Provider::GOOGLE"), [`GITHUB`](#associatedconstant.GITHUB "associated constant laravel::auth::social::Provider::GITHUB"), and [`MICROSOFT`](#associatedconstant.MICROSOFT "associated constant laravel::auth::social::Provider::MICROSOFT"), and an application adds others with [`Drivers::extend`](struct.Drivers.md#method.extend "method laravel::auth::social::Drivers::extend"). As a route parameter, a provider parses from any name, and [`redirect`](fn.redirect.md "fn laravel::auth::social::redirect") and [`user`](fn.user.md "fn laravel::auth::social::user") respond with a `404` for a name that no provider is registered under. In a model, a provider is stored as its name.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#86)

### `impl Provider`

<a id="associatedconstant.GOOGLE"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#88)

#### `pub const GOOGLE: Self`

Google accounts, through OpenID Connect.

<a id="associatedconstant.GITHUB"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#90)

#### `pub const GITHUB: Self`

GitHub accounts, through OAuth.

<a id="associatedconstant.MICROSOFT"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#92)

#### `pub const MICROSOFT: Self`

Microsoft work, school, and personal accounts, through OpenID Connect.

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#95)

#### `pub fn new(name: impl Into<Cow<'static, str>>) -> Self`

A provider by name, such as `gitlab`.

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#101)

#### `pub fn as_str(&self) -> &str`

The provider’s name.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl Clone for Provider`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

#### `fn clone(&self) -> Self`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl Debug for Provider`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Decode-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#173)

### `impl Decode for Provider`

<a id="method.decode"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#174)

#### `fn decode(row: &AnyRow, index: usize) -> Result<Self>`

Decode the column at the zero-based position `index`. [Read more](../../db/trait.Decode.md#tymethod.decode)

<a id="associatedconstant.NULLABLE"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db/neutral/row.rs#324)

#### `const NULLABLE: bool = false`

Whether SQL NULL decodes into this type, as it does into `Option<T>`. When `false`, `AnyRow::try_get` fails on NULL without calling [`Decode::decode`](../../db/trait.Decode.md#tymethod.decode "associated function laravel::db::Decode::decode").

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Provider](struct.Provider.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

#### `fn deserialize<__D>(__deserializer: __D) -> Result<Self, __D::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Display-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#136)

### `impl Display for Provider`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#137)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl Eq for Provider`

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#167)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&&'a [Provider](struct.Provider.md)\> for [Value](../../db/enum.Value.md)\<'a\>

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#168)

#### `fn from(provider: &&'a Provider) -> Self`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#161)

### impl\<'a\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<&'a [Provider](struct.Provider.md)\> for [Value](../../db/enum.Value.md)\<'a\>

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#162)

#### `fn from(provider: &'a Provider) -> Self`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#106)

### `impl From<&'static str> for Provider`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#107)

#### `fn from(name: &'static str) -> Self`

Converts to this type from the input type.

<a id="impl-From%3C%26Provider%3E-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#118)

### `impl From<&Provider> for Provider`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#119)

#### `fn from(provider: &Provider) -> Self`

Converts to this type from the input type.

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#155)

### `impl From<Provider> for Value<'_>`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#156)

#### `fn from(provider: Provider) -> Self`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#112)

### `impl From<String> for Provider`

<a id="method.from-5"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#113)

#### `fn from(name: String) -> Self`

Converts to this type from the input type.

<a id="impl-Hash-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl Hash for Provider`

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

#### `fn hash<__H: Hasher>(&self, state: &mut __H)`

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-JsonElement-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#147)

### `impl JsonElement for Provider`

<a id="impl-Nullable-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#149)

### `impl Nullable for Provider`

<a id="method.null"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#150)

#### `fn null() -> Value<'static>`

SQL NULL with this type’s encoding.

<a id="impl-Ord-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl Ord for Provider`

<a id="method.cmp"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

#### `fn cmp(&self, other: &Self) -> Ordering`

This method returns an [`Ordering`](https://doc.rust-lang.org/nightly/core/cmp/enum.Ordering.html "enum core::cmp::Ordering") between `self` and `other`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#tymethod.cmp)

<a id="method.max"></a>

1.21.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1098-1100)

#### `fn max(self, other: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Compares and returns the maximum of two values. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.max)

<a id="method.min"></a>

1.21.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1137-1139)

#### `fn min(self, other: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Compares and returns the minimum of two values. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.min)

<a id="method.clamp"></a>

1.50.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1163-1165)

#### `fn clamp(self, min: Self, max: Self) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Restrict a value to a certain interval. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.clamp)

<a id="method.clamp_to"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1198-1201)

#### `fn clamp_to<R>(self, range: R) -> Self`

where Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html), R: [ClampBounds](https://doc.rust-lang.org/nightly/core/cmp/clamp/trait.ClampBounds.html)\<Self\>,

🔬This is a nightly-only experimental API. (`clamp_to`)

Restrict a value to a certain range. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.Ord.html#method.clamp_to)

<a id="impl-PartialEq-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl PartialEq for Provider`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

#### `fn eq(&self, other: &Self) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialEq%3C%26str%3E-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#130)

### `impl PartialEq<&str> for Provider`

<a id="method.eq-1"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#131)

#### `fn eq(&self, other: &&str) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne-1"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialEq%3Cstr%3E-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#124)

### `impl PartialEq<str> for Provider`

<a id="method.eq-2"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#125)

#### `fn eq(&self, other: &str) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne-2"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-PartialOrd-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl PartialOrd for Provider`

<a id="method.partial_cmp"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

#### `fn partial_cmp(&self, other: &Self) -> Option<Ordering>`

This method returns an ordering between `self` and `other` values if one exists. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#tymethod.partial_cmp)

<a id="method.lt"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1503)

#### `fn lt(&self, other: &Rhs) -> bool`

Tests less than (for `self` and `other`) and is used by the `<` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.lt)

<a id="method.le"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1521)

#### `fn le(&self, other: &Rhs) -> bool`

Tests less than or equal to (for `self` and `other`) and is used by the `<=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.le)

<a id="method.gt"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1539)

#### `fn gt(&self, other: &Rhs) -> bool`

Tests greater than (for `self` and `other`) and is used by the `>` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.gt)

<a id="method.ge"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#1557)

#### `fn ge(&self, other: &Rhs) -> bool`

Tests greater than or equal to (for `self` and `other`) and is used by the `>=` operator. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialOrd.html#method.ge)

<a id="impl-Serialize-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl Serialize for Provider`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

#### `fn serialize<__S>(&self, __serializer: __S) -> Result<__S::Ok, __S::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Provider"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/auth/social/mod.rs#82)

### `impl StructuralPartialEq for Provider`
