> Laravel Rust 0.1.4 · `laravel::validation::RuleError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/enum.RuleError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rule_error.rs#23)

[laravel](../index.md)::[validation](index.md)

# Enum RuleError 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rule_error.rs#23)

``` rust
pub enum RuleError {
    Invalid(String),
    Failed(Error),
}
```

The error a custom rule returns: a rejected field, or a check that couldn’t run.

To reject invalid input, return [`RuleError::invalid`](#method.invalid "associated function laravel::validation::RuleError::invalid") or [`Field::reject`](struct.Field.md#method.reject "method laravel::validation::Field::reject"). Propagate service and I/O errors with `?`, including [`laravel::Result`](../type.Result.md "type laravel::Result") failures from the database or cache. Those errors stop validation and reach the application’s error handler with their original status, headers, and location.

``` rust
use laravel::validation::{Field, RuleError, ValidationRule};

struct NotReserved;

impl ValidationRule for NotReserved {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        match field.value.and_then(|value| value.as_str()) {
            Some("admin" | "root") => Err(RuleError::invalid("This username is reserved.")),
            _ => Ok(()),
        }
    }
}
```

<a id="variants"></a>

## Variants

<a id="variant.Invalid"></a>

### Invalid([String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html))

The field is invalid. The string is the message to show for the field.

<a id="variant.Failed"></a>

### Failed([Error](../struct.Error.md))

The check couldn’t run, such as when the database is unavailable.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-RuleError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rule_error.rs#30)

### `impl RuleError`

<a id="method.invalid"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rule_error.rs#33)

#### `pub fn invalid(message: impl Into<String>) -> RuleError`

Returns an error that rejects the field with `message` as written. Placeholders such as `:attribute` stay as they are, so use [`Field::reject`](struct.Field.md#method.reject "method laravel::validation::Field::reject") to fill them in.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-RuleError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rule_error.rs#22)

### `impl Debug for RuleError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rule_error.rs#22)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3CE%3E-for-RuleError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rule_error.rs#40)

### impl\<E\> [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<E\> for [RuleError](enum.RuleError.md)

where [Error](../struct.Error.md): [From](https://doc.rust-lang.org/nightly/core/convert/trait.From.html)\<E\>,

Converts any error that [`laravel::Error`](../struct.Error.md "struct laravel::Error") converts from into [`RuleError::Failed`](#variant.Failed "variant laravel::validation::RuleError::Failed"), so `?` works on I/O errors, `anyhow::Error`, and `laravel::Error`.

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rule_error.rs#45)

#### `fn from(error: E) -> RuleError`

Converts to this type from the input type.
