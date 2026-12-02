> Laravel Rust 0.1.4 · `laravel::hash::Password` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/hash/struct.Password.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#266)

[laravel](../index.md)::[hash](index.md)

# Struct Password 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#266)

``` rust
pub struct Password(/* private fields */);
```

A plain-text password from a form, such as a login or sign-up form’s `password` field.

A `Password` deserializes from a string. The debug output is `Password([redacted])`, and the type implements neither `Serialize` nor `Display`, so a form struct that holds one can’t write the password to a log line or a response by accident. Pass it straight to [`make`](fn.make.md "fn laravel::hash::make") or [`check`](fn.check.md "fn laravel::hash::check").

In a struct that derives `Validate`, a `Password` field must be a string of at most [`MAX_PASSWORD_BYTES`](constant.MAX_PASSWORD_BYTES.md "constant laravel::hash::MAX_PASSWORD_BYTES"). A password too long to hash fails validation with a message on the field.

``` rust
use laravel::hash::Password;

#[derive(Debug, serde::Deserialize)]
struct Login {
    email: String,
    password: Password,
}

let login: Login = serde_json::from_str(r#"{"email": "taylor@example.com", "password": "secret"}"#)?;

assert_eq!(login.password.as_str(), "secret");
assert!(!format!("{login:?}").contains("secret"));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#299)

### `impl Password`

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#302)

#### `pub fn as_str(&self) -> &str`

Returns the password as it was submitted.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-AsRef%3Cstr%3E-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#313)

### `impl AsRef<str> for Password`

<a id="method.as_ref"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#314)

#### `fn as_ref(&self) -> &str`

Converts this type into a shared reference of the (usually inferred) input type.

<a id="impl-Clone-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#265)

### `impl Clone for Password`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#265)

#### `fn clone(&self) -> Password`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#307)

### `impl Debug for Password`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#308)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#268)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Password](struct.Password.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#269)

#### `fn deserialize<D>( deserializer: D, ) -> Result<Password, <D as Deserializer<'de>>::Error>`

where D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Eq-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#265)

### `impl Eq for Password`

<a id="impl-FillValue%3COption%3CPasswordHash%3E%3E-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<Option<PasswordHash>> for Password`

<a id="method.fill"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<PasswordHash>, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3COption%3CPasswordHash%3E%3E-for-%26Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<Option<PasswordHash>> for &Password`

<a id="method.fill-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<Option<PasswordHash>, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CPasswordHash%3E-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for Password`

<a id="method.fill-2"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-FillValue%3CPasswordHash%3E-for-%26Password"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

### `impl FillValue<PasswordHash> for &Password`

<a id="method.fill-3"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/write.rs#208)

#### `fn fill( self, ) -> impl Future<Output = Result<PasswordHash, Error>> + Send + 'static`

Resolves the column’s value. [Read more](../model/trait.FillValue.md#tymethod.fill)

<a id="impl-From%3C%26str%3E-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#325)

### `impl From<&str> for Password`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#326)

#### `fn from(password: &str) -> Password`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#319)

### `impl From<String> for Password`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#320)

#### `fn from(password: String) -> Password`

Converts to this type from the input type.

<a id="impl-PartialEq-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#265)

### `impl PartialEq for Password`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#265)

#### `fn eq(&self, other: &Password) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Project-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1213)

### `impl Project for Password`

<a id="method.project"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1214)

#### `fn project<'a>( &'a self, _: Option<&'a InputValue>, _: &str, _: &ProjectContext, ) -> Decoded<'a>`

<a id="associatedconstant.HAS_TRANSFORM"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1093)

#### `const HAS_TRANSFORM: bool = false`

<a id="method.transform"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1097)

#### `fn transform(&mut self)`

<a id="impl-StructuralPartialEq-for-Password"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/hash/mod.rs#265)

### `impl StructuralPartialEq for Password`

<a id="impl-Validate-for-Password"></a>



### `impl Validate for Password`

<a id="method.declared_rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#517)

#### `fn declared_rules() -> Rules`

Returns the input’s rules, in declaration order. A parent type applies these rules to its nested fields, list fields, and map fields of this type.

<a id="method.form"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#299)

#### `fn form() -> &'static str`

Returns the name of the form the input’s errors belong to: `default`, unless the derive names another with `#[validate(form = "login")]`. Errors without a form name that a handler returns after validating the input, such as with \[`invalid!`\], belong to this form too.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#331)

#### `fn validate(&self) -> impl Future<Output = Result<(), ValidationError>> + Send`

where Self: [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

Validates this value against its declared rules without an HTTP request. [Read more](../validation/trait.Validate.md#method.validate)
