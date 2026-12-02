> Laravel Rust 0.1.4 · `laravel::validation::InvalidInput` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/struct.InvalidInput.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#49)

[laravel](../index.md)::[validation](index.md)

# Struct InvalidInput 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#49)

``` rust
pub struct InvalidInput { /* private fields */ }
```

Field errors for invalid input, with messages keyed by field path, such as `user.email`.

As a response, `InvalidInput` is a `422 Unprocessable Content`. A JSON request receives this body:

``` text
{ "message": "The email field is required.", "errors": { "email": ["The email field is required."] } }
```

A browser request with a session gets a redirect back with the errors and old input instead, no matter which code created the `InvalidInput`. [`Request::parse`](../http/struct.Request.md#method.parse "method laravel::http::Request::parse") returns an `InvalidInput` that names each field that doesn’t fit the type, and [`Request::validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate") adds the errors from the declared rules. Serializing an `InvalidInput` writes only the messages, keyed by field.

``` rust
use laravel::validation::InvalidInput;

let errors = InvalidInput::new().with("email", "This email address is already taken.");
assert_eq!(errors.errors()["email"], ["This email address is already taken."]);
```

A page with several forms uses [`for_form`](#method.for_form "method laravel::validation::InvalidInput::for_form") to show each form’s errors next to that form. Errors without a form name belong to the `default` form. When a handler returns them after validating a type with `#[validate(form = "..")]`, such as with \[`invalid!`\], they belong to that type’s form instead, like the rule errors from the same request.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#55)

### `impl InvalidInput`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#58)

#### `pub fn new() -> InvalidInput`

Returns an empty set of errors without a form name.

<a id="method.with"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#65)

#### `pub fn with( self, field: impl Into<String>, message: impl Into<String>, ) -> InvalidInput`

Adds a message for a field and returns the errors, for building them in one expression. A field may have several messages.

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#71)

#### `pub fn add( &mut self, field: impl Into<String>, message: impl Into<String>, ) -> &mut InvalidInput`

Adds a message for a field, after any messages it already has.

<a id="method.errors"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#78)

#### `pub const fn errors(&self) -> &IndexMap<String, Vec<String>>`

Returns the messages by field, in the order they were added.

<a id="method.is_empty"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#84)

#### `pub fn is_empty(&self) -> bool`

Returns whether no field has a message.

<a id="method.for_form"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#109)

#### `pub fn for_form(self, form: impl Into<String>) -> InvalidInput`

Names the form the errors belong to, for a page with several forms.

Views read a named form’s errors with `error("email", form="login")`. An explicit name takes precedence over the request’s `_form` field and the validated type’s name. JSON responses don’t include the form’s name.

``` rust
use laravel::validation::InvalidInput;

let errors = InvalidInput::new()
    .with("email", "These credentials do not match our records.")
    .for_form("login");

assert_eq!(errors.form(), "login");
```

<a id="method.form"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#117)

#### `pub fn form(&self) -> &str`

Returns the name of the form the errors belong to. It’s `default` unless [`for_form`](#method.for_form "method laravel::validation::InvalidInput::for_form") named another form.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

### `impl Clone for InvalidInput`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

#### `fn clone(&self) -> InvalidInput`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

### `impl Debug for InvalidInput`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

### `impl Default for InvalidInput`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

#### `fn default() -> InvalidInput`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

### impl\<'de\> [Deserialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html)\<'de\> for [InvalidInput](struct.InvalidInput.md)

<a id="method.deserialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

#### `fn deserialize<__D>( __deserializer: __D, ) -> Result<InvalidInput, <__D as Deserializer<'de>>::Error>`

where \_\_D: [Deserializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserializer.html)\<'de\>,

Deserialize this value from the given Serde deserializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.Deserialize.html#tymethod.deserialize)

<a id="impl-Display-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#139)

### `impl Display for InvalidInput`

Writes the first message and the number of remaining messages, such as “The name field is required. (and 1 more error)”, or “The given data was invalid.” when there are no messages.

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#140)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-Eq-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

### `impl Eq for InvalidInput`

<a id="impl-Error-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#155)

### `impl Error for InvalidInput`

<a id="method.source"></a>

1.30.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#111)

#### `fn source(&self) -> Option<&(dyn Error + 'static)>`

Returns the lower-level source of this error, if any. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source)

<a id="method.description"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#137)

#### `fn description(&self) -> &str`

👎Deprecated since 1.42.0:

use the Display impl or to_string()

[Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.description)

<a id="method.cause"></a>

1.0.0 · [Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#147)

#### `fn cause(&self) -> Option<&dyn Error>`

👎Deprecated since 1.33.0:

replaced by Error::source, which can support downcasting

Replaced by [`Error::source`](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.source "method core::error::Error::source").

<a id="method.provide"></a>

[Source](https://doc.rust-lang.org/nightly/src/core/error.rs.html#260)

#### `fn provide<'a>(&'a self, request: &mut Request<'a>)`

🔬This is a nightly-only experimental API. (`error_generic_member_access`)

Provides type-based access to context intended for error reports. [Read more](https://doc.rust-lang.org/nightly/core/error/trait.Error.html#method.provide)

<a id="impl-PartialEq-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

### `impl PartialEq for InvalidInput`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

#### `fn eq(&self, other: &InvalidInput) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Serialize-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

### `impl Serialize for InvalidInput`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

#### `fn serialize<__S>( &self, __serializer: __S, ) -> Result<<__S as Serializer>::Ok, <__S as Serializer>::Error>`

where \_\_S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-InvalidInput"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/invalid_input.rs#46)

### `impl StructuralPartialEq for InvalidInput`
