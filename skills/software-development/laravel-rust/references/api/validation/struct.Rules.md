> Laravel Rust 0.1.4 · `laravel::validation::Rules` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.Rules.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1042)

[laravel](../index.md)::[validation](index.md)

# Struct Rules 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1042)

``` rust
pub struct Rules(/* private fields */);
```

A set of rules keyed by input field, with dotted paths for nested fields and list items.

``` rust
use laravel::validation::{Rule, Rules};
use serde_json::json;

let rules = Rules::new().field("name", [Rule::required(), Rule::string(), Rule::max_length(100)]);
let input = serde_json::from_value(json!({ "name": "Taylor" }))?;

assert!(rules.validate(&input).await.is_ok());
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1096)

### `impl Rules`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1099)

#### `pub fn new() -> Rules`

Returns an empty set of rules.

<a id="method.field"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1107)

#### `pub fn field<M>( self, name: impl Into<String>, rules: impl IntoRules<M>, ) -> Rules`

Adds rules for a field, after any rules the field already has. Pass an array or `Vec` of [`Rule`](struct.Rule.md "struct laravel::validation::Rule")s, or a tuple to mix them with rule objects such as `Unique`, as in `(Rule::required(), Rule::unique_in::<String>("users", "email"))`.

<a id="method.label"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1135)

#### `pub fn label(self, name: impl Into<String>, label: impl Into<String>) -> Rules`

Sets the field’s label, which messages show for `:attribute`. The errors stay keyed by the field’s path.

``` rust
use laravel::validation::{Rule, Rules, ValidationError};
use serde_json::json;

let rules = Rules::new()
    .field("email", [Rule::required().message("Please enter your :attribute.")])
    .label("email", "email address");

let input = serde_json::from_value(json!({}))?;

let Err(ValidationError::Invalid(errors)) = rules.validate(&input).await else {
    unreachable!();
};

assert_eq!(errors.errors()["email"], ["Please enter your email address."]);
```

<a id="method.invalid"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1144)

#### `pub fn invalid( self, name: impl Into<String>, message: impl Into<String>, ) -> Rules`

Replaces the message shown when a value doesn’t fit the field’s type, such as text for an integer field or a malformed UUID. Failures of rules declared on the field keep their own messages.

<a id="method.item_label"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1172)

#### `pub fn item_label( self, name: impl Into<String>, label: impl Into<String>, ) -> Rules`

Sets the label that messages show for each entry of a list or map field. The field itself keeps its own [`label`](#method.label "method laravel::validation::Rules::label").

``` rust
use laravel::validation::{Rule, Rules, ValidationError};
use serde_json::json;

let rules = Rules::new()
    .each_value("tags", [Rule::required().message("Tag #:position cannot be blank.")])
    .item_label("tags", "tag");

let input = serde_json::from_value(json!({ "tags": [""] }))?;

let Err(ValidationError::Invalid(errors)) = rules.validate(&input).await else {
    unreachable!();
};

assert_eq!(errors.errors()["tags.0"], ["Tag #1 cannot be blank."]);
```

<a id="method.item_invalid"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1179)

#### `pub fn item_invalid( self, name: impl Into<String>, message: impl Into<String>, ) -> Rules`

Replaces the message shown when an entry of a list or map doesn’t fit its item type.

<a id="method.nullable"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1186)

#### `pub fn nullable(self, name: impl Into<String>) -> Rules`

Allows null for a field. When the field is null, its non-implicit rules don’t run.

<a id="method.sometimes"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1194)

#### `pub fn sometimes(self, name: impl Into<String>) -> Rules`

Checks a field only when the input has it. When the field is missing, none of its rules run, including `required`. The derive calls this for a [`Sometimes`](enum.Sometimes.md "enum laravel::validation::Sometimes") field.

<a id="method.alias"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1202)

#### `pub fn alias(self, name: impl Into<String>, alias: impl Into<String>) -> Rules`

Accepts another input name for a field, like serde’s `alias`. When the input has both names, the primary name’s value is used.

<a id="method.nested"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1238)

#### `pub fn nested<T>(self, name: impl Into<String>) -> Rules`

where T: [Validate](trait.Validate.md) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Validates a submitted object with the rules of its type, `T`. The rules are built when validation first needs them. This replaces the field’s [`each`](#method.each "method laravel::validation::Rules::each") or [`each_value`](#method.each_value "method laravel::validation::Rules::each_value") rules.

The nested rules don’t check whether the object is present. Decoding or a `required` rule on the field reports a missing object. When a nullable object is null, its fields’ rules don’t run.

``` rust
use laravel::validation::{Rules, Validate, ValidationError};
use serde_json::json;

#[derive(Validate)]
struct Address {
    #[validate(required)]
    city: String,
}

let rules = Rules::new().nested::<Address>("address");
let input = serde_json::from_value(json!({ "address": {} }))?;

let Err(ValidationError::Invalid(errors)) = rules.validate(&input).await else {
    unreachable!();
};

assert!(errors.errors().contains_key("address.city"));
```

<a id="method.each"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1275)

#### `pub fn each<T>(self, name: impl Into<String>) -> Rules`

where T: [Validate](trait.Validate.md) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Validates every object in a list with the rules of the item type, `T`. This replaces the field’s [`nested`](#method.nested "method laravel::validation::Rules::nested") schema and runs alongside any [`each_value`](#method.each_value "method laravel::validation::Rules::each_value") rules on the field.

The item rules are built when validation first needs them, so an input type may contain a list of itself.

``` rust
use laravel::validation::{Rules, Validate, ValidationError};
use serde_json::json;

#[derive(Validate)]
struct LineItem {
    #[validate(required, max_length(20))]
    sku: String,
}

let rules = Rules::new().each::<LineItem>("items");
let input = serde_json::from_value(json!({ "items": [{ "sku": "" }] }))?;

let Err(ValidationError::Invalid(errors)) = rules.validate(&input).await else {
    unreachable!();
};

assert!(errors.errors().contains_key("items.0.sku"));
```

<a id="method.each_value"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1301)

#### `pub fn each_value<M>( self, name: impl Into<String>, rules: impl IntoRules<M>, ) -> Rules`

Applies rules to every value in a list, in declaration order. On a typed list or map, these rules run before each entry’s own [`Validate`](trait.Validate.md "trait laravel::validation::Validate") schema; on a non-collection [`nested`](#method.nested "method laravel::validation::Rules::nested") field, this replaces the nested schema.

``` rust
use laravel::validation::{Rule, Rules, ValidationError};
use serde_json::json;

let rules = Rules::new().each_value("tags", [Rule::required(), Rule::string(), Rule::max_length(20)]);
let input = serde_json::from_value(json!({ "tags": ["rust", ""] }))?;

let Err(ValidationError::Invalid(errors)) = rules.validate(&input).await else {
    unreachable!();
};

assert!(errors.errors().contains_key("tags.1"));
```

<a id="method.keyed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1323)

#### `pub fn keyed(self, name: impl Into<String>) -> Rules`

Treats the field as a map, so its [`each`](#method.each "method laravel::validation::Rules::each") and [`each_value`](#method.each_value "method laravel::validation::Rules::each_value") rules check the value under every key, such as `labels.home`, not only list indexes.

<a id="method.nullable_items"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1331)

#### `pub fn nullable_items(self, name: impl Into<String>) -> Rules`

Allows null entries in a list field. For a null entry, the entry’s non-implicit rules don’t run.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1362)

#### `pub async fn validate( &self, input: &Map<String, Value>, ) -> Result<(), ValidationError>`

Validates input without a request, collecting the errors of every field and list entry.

Non-implicit rules don’t run on missing fields or blank strings. They run on a submitted null unless the field is [`nullable`](#method.nullable "method laravel::validation::Rules::nullable"). When a built-in presence rule such as `required` fails, the field’s remaining rules don’t run. With [`Rule::bail`](struct.Rule.md#method.bail "associated function laravel::validation::Rule::bail"), any failed rule stops the field’s remaining rules, including the rules of its children.

<a id="errors"></a>

##### [§](#errors)Errors

Returns [`ValidationError::Invalid`](enum.ValidationError.md#variant.Invalid "variant laravel::validation::ValidationError::Invalid") when fields fail. Returns [`ValidationError::Failed`](enum.ValidationError.md#variant.Failed "variant laravel::validation::ValidationError::Failed") when a custom rule’s check can’t run, which stops validation. It also returns `Failed` when a field has list entry settings, such as [`item_label`](#method.item_label "method laravel::validation::Rules::item_label") or [`nullable_items`](#method.nullable_items "method laravel::validation::Rules::nullable_items"), without [`each`](#method.each "method laravel::validation::Rules::each") or [`each_value`](#method.each_value "method laravel::validation::Rules::each_value").

Without a request, the errors don’t carry old input for a form redirect, as the errors from [`Request::validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate") do. Rules that read the request, such as `current_password`, return a [`ValidationError::Failed`](enum.ValidationError.md#variant.Failed "variant laravel::validation::ValidationError::Failed") with a `500`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1041)

### `impl Debug for Rules`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1041)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1041)

### `impl Default for Rules`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#1041)

#### `fn default() -> Rules`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
