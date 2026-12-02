> Laravel Rust 0.1.4 · `laravel::validation::Sometimes` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/enum.Sometimes.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#44)

[laravel](../index.md)::[validation](index.md)

# Enum Sometimes 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#44)

``` rust
pub enum Sometimes<T> {
    Missing,
    Present(T),
}
```

An input field that the request may leave out, for a form or API that sends only the fields it changes.

A field that the request leaves out is [`Missing`](#variant.Missing "variant laravel::validation::Sometimes::Missing"), and a field that it sends is [`Present`](#variant.Present "variant laravel::validation::Sometimes::Present"). A `Sometimes<Option<T>>` field holds `Present(None)` when the request sends `null`, or sends an empty text input that `ConvertEmptyStringsToNull` turns into `null`.

A [`Fill`](../model/derive.Fill.md) struct skips a `Missing` field, so an update keeps the column’s value and a create leaves the column to its database default. Validation skips every rule of a missing field, including `required`.

[`Valid`](super::Valid), [`Json`](../http/struct.Json.md), and [`Request::parse`](../http/struct.Request.md#method.parse) decode a field the request leaves out as `Missing`. Other deserializers, such as `serde_json`, need `#[serde(default)]` on the field. [`#[laravel::input]`](crate::input) adds that attribute for you.

``` rust
use laravel::validation::{Sometimes, Valid, Validate};
use serde::Deserialize;

#[derive(Deserialize, Validate)]
#[validate(anyone)]
pub struct EditProfile {
    #[validate(required, max_length(255))]
    pub name: Sometimes<String>,
    #[validate(max_length(1000))]
    pub bio: Sometimes<Option<String>>,
}

async fn update(Valid(input): Valid<EditProfile>) -> &'static str {
    match input.bio {
        Sometimes::Missing => "Kept the bio",
        Sometimes::Present(None) => "Removed the bio",
        Sometimes::Present(Some(_)) => "Saved the bio",
    }
}
```

<a id="variants"></a>

## Variants

<a id="variant.Missing"></a>

### Missing

The request left the field out.

<a id="variant.Present"></a>

### Present(T)

The request sent the field.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#52)

### impl\<T\> [Sometimes](enum.Sometimes.md)\<T\>

<a id="method.present"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#54)

#### `pub const fn present(&self) -> Option<&T>`

Returns the value the request sent, or `None` when it left the field out.

<a id="method.is_missing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#62)

#### `pub const fn is_missing(&self) -> bool`

Returns whether the request left the field out.

<a id="impl-Sometimes%3COption%3CT%3E%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#67)

### impl\<T\> [Sometimes](enum.Sometimes.md)\<[Option](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)\<T\>\>

<a id="method.is_null"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#69)

#### `pub const fn is_null(&self) -> bool`

Returns whether the request sent `null`, which clears the column that the field fills.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

#### `fn clone(&self) -> Sometimes<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

### impl\<T\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

<a id="impl-Debug-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [Sometimes](enum.Sometimes.md)\<T\>

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

#### `fn default() -> Sometimes<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#76)

### impl\<'de, T\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [Sometimes](enum.Sometimes.md)\<T\>

where T: [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\>,

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#77)

#### `fn deserialize<D>( deserializer: D, ) -> Result<Sometimes<T>, <D as Deserializer<'de>>::Error>`

where D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Eq-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

### impl\<T\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-PartialEq-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

#### `fn eq(&self, other: &Sometimes<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Project-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1328)

### impl\<T\> [Project](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/decoded/trait.Project.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [Project](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/decoded/trait.Project.html),

<a id="associatedconstant.HAS_TRANSFORM"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1329)

#### `const HAS_TRANSFORM: bool = T::HAS_TRANSFORM`

<a id="method.project"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1331)

#### `fn project<'a>( &'a self, raw: Option<&'a InputValue>, path: &str, ctx: &ProjectContext, ) -> Decoded<'a>`

<a id="method.transform"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#1338)

#### `fn transform(&mut self)`

<a id="impl-StructuralPartialEq-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/validation/sometimes.rs#43)

### impl\<T\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="impl-TransformText-for-Sometimes%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#93)

### impl\<T\> [TransformText](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/decoded/trait.TransformText.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [TransformText](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/decoded/trait.TransformText.html),

<a id="method.transform_text"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/decoded.rs#94)

#### `fn transform_text(&mut self, transform: TextTransform)`

<a id="impl-Validate-for-Sometimes%3CT%3E"></a>



### impl\<T\> [Validate](trait.Validate.md) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [Validate](trait.Validate.md),

<a id="method.declared_rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#437)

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

Validates this value against its declared rules without an HTTP request. [Read more](trait.Validate.md#method.validate)

<a id="impl-ValidateFields-for-Sometimes%3CT%3E"></a>



### impl\<T\> [ValidateFields](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/__private/trait.ValidateFields.html) for [Sometimes](enum.Sometimes.md)\<T\>

where T: [ValidateFields](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/__private/trait.ValidateFields.html),

<a id="associatedtype.Fields"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#273)

#### `type Fields = <T as ValidateFields>::Fields`

<a id="method.fields"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#275)

#### `fn fields() -> <Sometimes<T> as ValidateFields>::Fields`
