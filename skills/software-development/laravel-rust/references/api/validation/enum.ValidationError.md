> Laravel Rust 0.1.4 · `laravel::validation::ValidationError` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/enum.ValidationError.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#41)

[laravel](../index.md)::[validation](index.md)

# Enum ValidationError 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#41)

``` rust
pub enum ValidationError {
    Invalid(InvalidInput),
    Failed(Error),
}
```

The error from validating input: field errors, or a failure that stopped validation.

[`Request::validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate"), [`Validate::validate`](trait.Validate.md#method.validate "method laravel::validation::Validate::validate"), and [`Rules::validate`](struct.Rules.md#method.validate "method laravel::validation::Rules::validate") return this error, so a handler can match the field errors without downcasting. When a handler that returns [`laravel::Result`](../type.Result.md "type laravel::Result") propagates it with `?`, the response is the usual validation response for field errors, or the usual error response for a failure.

``` rust
use laravel::prelude::*;
use laravel::validation::{Validate, ValidationError};

#[derive(serde::Deserialize, Validate)]
#[validate(anyone)]
struct Input {
    #[validate(required)]
    name: String,
}

async fn store(request: Request) -> laravel::Result<Response> {
    let input = match request.validate::<Input>().await {
        Ok(input) => input,
        Err(ValidationError::Invalid(errors)) => {
            return Ok(Response::new((
                StatusCode::UNPROCESSABLE_ENTITY,
                view("users.create", data! { title => "Create a user" })
                    .with_errors(&errors)
                    .with_input(&request),
            )));
        }
        Err(ValidationError::Failed(error)) => return Err(error),
    };

    Ok(Response::new(format!("Hello, {}", input.name)))
}
```

<a id="variants"></a>

## Variants

<a id="variant.Invalid"></a>

### Invalid([InvalidInput](struct.InvalidInput.md))

One or more fields failed their rules or didn’t decode into the field’s type.

<a id="variant.Failed"></a>

### Failed([Error](../struct.Error.md))

Validation stopped before it finished. This holds a `403` when `authorize` returns `false`, or the error of a check that couldn’t run, such as when the database is unavailable.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-ValidationError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#40)

### `impl Debug for ValidationError`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#40)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Display-for-ValidationError"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#49)

### `impl Display for ValidationError`

<a id="method.fmt-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#50)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Display.html#tymethod.fmt)

<a id="impl-From%3CValidationError%3E-for-Error"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#58)

### `impl From<ValidationError> for Error`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/validation_error.rs#60)

#### `fn from(error: ValidationError) -> Error`

Converts to this type from the input type.
