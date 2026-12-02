> Laravel Rust 0.1.4 · `laravel::validation::ValidationRule` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/trait.ValidationRule.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#896)

[laravel](../index.md)::[validation](index.md)

# Trait ValidationRule 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#896)

``` rust
pub trait ValidationRule: Send + Sync {
    // Required method
    fn validate(
        &self,
        field: &Field<'_>,
    ) -> impl Future<Output = Result<(), RuleError>> + Send;

    // Provided method
    fn implicit(&self) -> bool { ... }
}
```

A custom validation rule, written by an application or package.

A rule doesn’t run on missing values, blank strings, or null on a nullable field, unless it’s [`implicit`](#method.implicit "method laravel::validation::ValidationRule::implicit"). An implicit rule runs on those values too, but it doesn’t make the field required or stop the field’s later rules.

Validation awaits a field’s rules one at a time, in declared order, inside the request’s application context, so a rule may resolve services with [`resolve`](../fn.resolve.md "fn laravel::resolve"). [`Rule::custom`](struct.Rule.md#method.custom "associated function laravel::validation::Rule::custom") takes a `'static` rule, so the rule owns its configuration.

``` rust
use laravel::validation::{Field, RuleError, ValidationRule};

struct Slug;

impl ValidationRule for Slug {
    async fn validate(&self, field: &Field<'_>) -> Result<(), RuleError> {
        match field.value.and_then(|value| value.as_str()) {
            Some(value) if value.chars().all(|c| c.is_ascii_lowercase() || c == '-') => Ok(()),
            _ => Err(field.reject("The :attribute field must be a slug.")),
        }
    }
}

#[derive(serde::Deserialize, laravel::validation::Validate)]
struct Article {
    #[validate(required, Slug)]
    slug: String,
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#904)

#### `fn validate( &self, field: &Field<'_>, ) -> impl Future<Output = Result<(), RuleError>> + Send`

Checks the submitted field.

<a id="errors"></a>

##### [§](#errors)Errors

Return [`Field::reject`](struct.Field.md#method.reject "method laravel::validation::Field::reject") to reject the field with a message template, or [`RuleError::invalid`](enum.RuleError.md#method.invalid "associated function laravel::validation::RuleError::invalid") to reject it with literal text. Any other error, propagated with `?`, stops validation and reaches the error handler.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.implicit"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#908)

#### `fn implicit(&self) -> bool`

Returns whether the rule also runs on missing values, blank strings, and null on nullable fields. The default implementation returns `false`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-ValidationRule-for-Rule"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/rules.rs#1437)

### `impl ValidationRule for Rule`
