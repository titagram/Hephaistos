> Laravel Rust 0.1.4 · `laravel::validation::InputValue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/enum.InputValue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#38)

[laravel](../index.md)::[validation](index.md)

# Enum InputValue 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#38)

``` rust
pub enum InputValue {
    Null,
    Bool(bool),
    Number(Number),
    String(String),
    File(UploadedFile),
    Array(Vec<InputValue>),
    Object(IndexMap<String, InputValue>),
}
```

A submitted request value: a JSON or form value, or an [`UploadedFile`](../http/struct.UploadedFile.md "struct laravel::http::UploadedFile").

Validation rules and typed decoding read the same `InputValue` tree, so text fields and uploaded files share one structure without separate path lookups.

``` rust
use laravel::validation::{Field, InputValue, RuleError, ValidationRule};

struct ValidCsv;

impl ValidationRule for ValidCsv {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        let Some(file) = field.value.and_then(InputValue::as_file) else {
            return Err(field.reject("The :attribute field must be a CSV file."));
        };

        if file.client_extension() != Some("csv") {
            return Err(field.reject("The :attribute file must have a .csv extension."));
        }

        Ok(())
    }
}
```

<a id="variants"></a>

## Variants

<a id="variant.Null"></a>

### Null

A `null` value, including an empty string converted by [`ConvertEmptyStringsToNull`](../http/middleware/struct.ConvertEmptyStringsToNull.md "struct laravel::http::middleware::ConvertEmptyStringsToNull").

<a id="variant.Bool"></a>

### Bool([bool](https://doc.rust-lang.org/nightly/std/primitive.bool.html))

A JSON boolean.

<a id="variant.Number"></a>

### Number([Number](https://docs.rs/serde_json/1.0.151/x86_64-unknown-linux-gnu/serde_json/number/struct.Number.html))

A JSON number.

<a id="variant.String"></a>

### String([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

A text value from a query parameter, form field, or JSON string.

<a id="variant.File"></a>

### File([UploadedFile](../http/struct.UploadedFile.md))

A file uploaded with a `multipart/form-data` request.

<a id="variant.Array"></a>

### Array([Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<[InputValue](enum.InputValue.md)\>)

A list of submitted values, such as a JSON array or `tags[]` form fields.

<a id="variant.Object"></a>

### Object([IndexMap](https://docs.rs/indexmap/2.14.2/x86_64-unknown-linux-gnu/indexmap/map/struct.IndexMap.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html), [InputValue](enum.InputValue.md)\>)

A nested object of submitted values, such as a JSON object or `user[name]` form fields.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#56)

### `impl InputValue`

<a id="method.is_null"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#59)

#### `pub const fn is_null(&self) -> bool`

Returns whether this value is [`InputValue::Null`](#variant.Null "variant laravel::validation::InputValue::Null").

<a id="method.is_bool"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#65)

#### `pub const fn is_bool(&self) -> bool`

Returns whether this value is [`InputValue::Bool`](#variant.Bool "variant laravel::validation::InputValue::Bool").

<a id="method.is_number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#71)

#### `pub const fn is_number(&self) -> bool`

Returns whether this value is [`InputValue::Number`](#variant.Number "variant laravel::validation::InputValue::Number").

<a id="method.is_string"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#77)

#### `pub const fn is_string(&self) -> bool`

Returns whether this value is [`InputValue::String`](#variant.String "variant laravel::validation::InputValue::String").

<a id="method.is_file"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#83)

#### `pub const fn is_file(&self) -> bool`

Returns whether this value is [`InputValue::File`](#variant.File "variant laravel::validation::InputValue::File").

<a id="method.is_array"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#89)

#### `pub const fn is_array(&self) -> bool`

Returns whether this value is [`InputValue::Array`](#variant.Array "variant laravel::validation::InputValue::Array").

<a id="method.is_object"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#95)

#### `pub const fn is_object(&self) -> bool`

Returns whether this value is [`InputValue::Object`](#variant.Object "variant laravel::validation::InputValue::Object").

<a id="method.as_bool"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#101)

#### `pub const fn as_bool(&self) -> Option<bool>`

Returns the boolean if this value is [`InputValue::Bool`](#variant.Bool "variant laravel::validation::InputValue::Bool").

<a id="method.as_number"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#110)

#### `pub const fn as_number(&self) -> Option<&Number>`

Returns the number if this value is [`InputValue::Number`](#variant.Number "variant laravel::validation::InputValue::Number").

<a id="method.as_str"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#119)

#### `pub fn as_str(&self) -> Option<&str>`

Returns the string slice if this value is [`InputValue::String`](#variant.String "variant laravel::validation::InputValue::String").

<a id="method.as_file"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#128)

#### `pub const fn as_file(&self) -> Option<&UploadedFile>`

Returns the uploaded file if this value is [`InputValue::File`](#variant.File "variant laravel::validation::InputValue::File").

<a id="method.as_array"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#137)

#### `pub fn as_array(&self) -> Option<&[InputValue]>`

Returns the slice of items if this value is [`InputValue::Array`](#variant.Array "variant laravel::validation::InputValue::Array").

<a id="method.as_object"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#146)

#### `pub const fn as_object(&self) -> Option<&IndexMap<String, InputValue>>`

Returns the map of entries if this value is [`InputValue::Object`](#variant.Object "variant laravel::validation::InputValue::Object").

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#155)

#### `pub fn get(&self, key: &str) -> Option<&InputValue>`

Returns the entry under `key` if this value is [`InputValue::Object`](#variant.Object "variant laravel::validation::InputValue::Object").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#37)

### `impl Clone for InputValue`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#37)

#### `fn clone(&self) -> InputValue`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#37)

### `impl Debug for InputValue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#37)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26str%3E-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#226)

### `impl From<&str> for InputValue`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#227)

#### `fn from(text: &str) -> InputValue`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#220)

### `impl From<String> for InputValue`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#221)

#### `fn from(text: String) -> InputValue`

Converts to this type from the input type.

<a id="impl-From%3CUploadedFile%3E-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#214)

### `impl From<UploadedFile> for InputValue`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#215)

#### `fn from(file: UploadedFile) -> InputValue`

Converts to this type from the input type.

<a id="impl-From%3CValue%3E-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#201)

### `impl From<Value> for InputValue`

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#202)

#### `fn from(value: Value) -> InputValue`

Converts to this type from the input type.

<a id="impl-From%3Cbool%3E-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#232)

### `impl From<bool> for InputValue`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#233)

#### `fn from(value: bool) -> InputValue`

Converts to this type from the input type.

<a id="impl-PartialEq-for-InputValue"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#186)

### `impl PartialEq for InputValue`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/input.rs#187)

#### `fn eq(&self, other: &InputValue) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)
