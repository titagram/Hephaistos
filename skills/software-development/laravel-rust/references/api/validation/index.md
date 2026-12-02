> Laravel Rust 0.1.4 · `laravel::validation` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/mod.rs#1)

[laravel](../index.md)

# Module validation 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/validation/mod.rs#1)

Validation for the input that requests submit.

Describe a request’s input as a struct with rules on its fields, derive [`Validate`](trait.Validate.md "trait laravel::validation::Validate") for it, and take [`Valid<T>`](../prelude/struct.Valid.md "struct laravel::prelude::Valid") in a handler. The handler runs only when the input passes. When it fails, a JSON request gets a `422` response, and a browser form gets a redirect back with the errors and old input.

[`Rule`](struct.Rule.md "struct laravel::validation::Rule") lists the built-in rules, [`ValidationRule`](trait.ValidationRule.md "trait laravel::validation::ValidationRule") lets you write your own, and [`Rules`](struct.Rules.md "struct laravel::validation::Rules") builds rules at runtime. The [validation guide](../../manual/validation.md) walks through each step.

``` rust
use laravel::validation::{Valid, Validate};
use serde::Deserialize;

#[derive(Deserialize, Validate)]
#[validate(anyone)]
struct NewUser {
    #[validate(
        required.message("Please enter your :attribute."),
        max_length(100),
        label = "display name",
    )]
    name: String,
    #[validate(required, email)]
    email: String,
    #[validate(url("https"))]
    website: Option<String>,
    #[validate(between(0.0, 5.0))]
    rating: Option<f64>,
}

async fn store(Valid(user): Valid<NewUser>) -> String {
    format!("Hello, {}", user.name)
}
```

<a id="input"></a>

## [§](#input)Input

[`Valid`](../prelude/struct.Valid.md "struct laravel::validation::Valid") reads the query string and the request body, after input middleware such as `TrimStrings` and `ConvertEmptyStringsToNull` have run. Input decodes into your struct first, and rules then validate the decoded values. Presence rules such as `required` and `accepted` still check whether a field was submitted, so `accepted` on a `#[serde(default)]` checkbox fails when the box is unchecked. The errors list decoding errors and rule errors together, so a bad type in one field doesn’t hide a rule error in another. Validation stops once 1,000 fields have failed, so the errors for a very long list of bad items name only the first items.

The derive supports named structs and serde’s `rename`, `rename_all`, `alias`, `default`, and `skip` attributes. It applies child rules through nested structs, wrappers, lists, sets, maps, tuples, and type aliases. A field that uses `flatten` or `deserialize_with` needs a manual [`Validate`](trait.Validate.md "trait laravel::validation::Validate") implementation. Field names can’t contain dots, because a dot means nesting in a rule path.

Serde buffers the input for `untagged` enums and `flatten` fields, and the buffering may convert numbers through floating point before a [`Decimal`](../numeric/struct.Decimal.md "struct laravel::numeric::Decimal") field sees them. Send decimals on those paths as quoted strings.

<a id="field-transforms"></a>

## [§](#field-transforms)Field transforms

Mark string fields with `#[transform(lowercase)]` or `#[transform(uppercase)]` to normalize casing when request input decodes into a struct, before validation rules and handlers run. Transforms apply to `String`, `Newtype` wrappers around `String`, and `Option`, `Sometimes`, `Box`, `Vec`, set, and map fields that hold strings, across [`Valid`](../prelude/struct.Valid.md "struct laravel::validation::Valid"), [`ValidRequest`](struct.ValidRequest.md "struct laravel::validation::ValidRequest"), [`Request::validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate"), [`Request::parse`](../http/struct.Request.md#method.parse "method laravel::http::Request::parse"), [`Request::json`](../http/struct.Request.md#method.json "method laravel::http::Request::json"), and [`Request::query`](../http/struct.Request.md#method.query "method laravel::http::Request::query"). The request’s stored input is left unchanged, so flashed old input preserves what the client submitted.

``` rust
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
struct RegisterUser {
    #[transform(lowercase)]
    #[validate(required, email)]
    email: String,
    #[transform(uppercase)]
    #[validate(required, min_length(2), max_length(2))]
    country: String,
}
```

Non-string fields fail to compile:

[ⓘ](index.md)

``` rust
use laravel::prelude::*;

#[laravel::input]
#[validate(anyone)]
struct BadTransform {
    #[transform(lowercase)]
    age: u32,
}
```

<a id="field-references"></a>

## [§](#field-references)Field references

Rules that name another field, such as `required_if`, `gte`, and `after`, resolve the name relative to the object that declares the rule. In a list of objects, the name stays within the same entry.

In `#[validate(..)]`, reference fields by their Rust names without quotes, such as `required_if(shipping.country, "US")` or `after(starts_at)`. Every segment is checked at compile time and resolves to the field’s input name after serde renames. [`Rules`](struct.Rules.md "struct laravel::validation::Rules") that you build by hand name fields by their input names.

`required_if` does nothing when the other field is missing. The other value conditions treat a missing field as null. Numeric and date comparisons fail when the other field is missing, null, or malformed.

<a id="old-input"></a>

## [§](#old-input)Old input

When a failed validation or \[`invalid!`\] redirects back, or when a handler calls [`Redirect::with_input`](../http/struct.Redirect.md#method.with_input "method laravel::http::Redirect::with_input") or [`View::with_input`](../view/struct.View.md#method.with_input "method laravel::view::View::with_input"), the old input leaves out these values:

- The top-level `password`, `password_confirmation`, and `current_password` fields.
- Uploaded files.
- Every `Password` field of the validated type, at any depth, and its `_confirmation` field.

<a id="rules-that-read-the-request"></a>

## [§](#rules-that-read-the-request)Rules that read the request

These rules read the request, such as its route parameters or its logged-in user:

- `unique` with `ignore = user` or `ignore = route::<Team>("team")`.
- `unique` and `exists` with a `filter` that reads `route::<Project>("project")`.
- `current_password`.

[`Validate::validate`](trait.Validate.md#method.validate "method laravel::validation::Validate::validate") and [`Rules::validate`](struct.Rules.md#method.validate "method laravel::validation::Rules::validate") have no request, so these rules fail there with a `500`. `ignore = user` and `current_password` read the session guard’s user. On a route that has neither a session nor a request guard, they fail with a `500` whose message names the fix.

<a id="modules"></a>

## Modules

[regex](https://docs.rs/laravel-rust/0.1.4/laravel/validation/regex/index.html)  
The [regex](https://docs.rs/regex) crate that [`Rule::regex`](struct.Rule.md#method.regex "associated function laravel::validation::Rule::regex") uses. Use it to compile a pattern yourself and pass it to `Rule::from`, or to name the error type that `Rule::regex` returns. This crate provides routines for searching strings for matches of a [regular expression](https://en.wikipedia.org/wiki/Regular_expression) (aka “regex”). The regex syntax supported by this crate is similar to other regex engines, but it lacks several features that are not known how to implement efficiently. This includes, but is not limited to, look-around and backreferences. In exchange, all regex searches in this crate have worst case `O(m * n)` time complexity, where `m` is proportional to the size of the regex and `n` is proportional to the size of the string being searched.

<a id="structs"></a>

## Structs

[Exists](struct.Exists.md)  
The builder that [`Rule::exists`](trait.DatabaseRules.md#tymethod.exists "associated function laravel::validation::DatabaseRules::exists") and [`Rule::exists_in`](trait.DatabaseRules.md#tymethod.exists_in "associated function laravel::validation::DatabaseRules::exists_in") return. Use it to filter the rows the rule accepts. It converts into a [`Rule`](struct.Rule.md "struct laravel::validation::Rule").

[Field](struct.Field.md)  
A submitted field passed to a validation rule.

[InvalidInput](struct.InvalidInput.md)  
Field errors for invalid input, with messages keyed by field path, such as `user.email`.

[Message](struct.Message.md)  
A validation message template and its placeholder replacements.

[Number](struct.Number.md)  
A bound or divisor for the numeric rules, converted from a Rust integer or float.

[PasswordRule](struct.PasswordRule.md)  
What a new password must contain, such as at least 8 characters with a number.

[Rule](struct.Rule.md)  
A built-in or custom input validation rule.

[RuleValue](struct.RuleValue.md)  
A value that conditional and membership rules compare with, such as the `"ship"` in `Rule::required_if("delivery", "ship")`. Booleans, numbers, strings, JSON values, lists, and `Option`s convert into it.

[Rules](struct.Rules.md)  
A set of rules keyed by input field, with dotted paths for nested fields and list items.

[Unique](struct.Unique.md)  
The builder that [`Rule::unique`](trait.DatabaseRules.md#tymethod.unique "associated function laravel::validation::DatabaseRules::unique") and [`Rule::unique_in`](trait.DatabaseRules.md#tymethod.unique_in "associated function laravel::validation::DatabaseRules::unique_in") return. Use it to choose a row to skip and to filter the rows the rule checks. It converts into a [`Rule`](struct.Rule.md "struct laravel::validation::Rule").

[Valid](struct.Valid.md)  
Request input decoded and validated before the handler runs.

[ValidRequest](struct.ValidRequest.md)  
Validated input together with the request it came from.

<a id="enums"></a>

## Enums

[InputValue](enum.InputValue.md)  
A submitted request value: a JSON or form value, or an [`UploadedFile`](../http/struct.UploadedFile.md "struct laravel::http::UploadedFile").

[RuleError](enum.RuleError.md)  
The error a custom rule returns: a rejected field, or a check that couldn’t run.

[Sometimes](enum.Sometimes.md)  
An input field that the request may leave out, for a form or API that sends only the fields it changes.

[ValidationError](enum.ValidationError.md)  
The error from validating input: field errors, or a failure that stopped validation.

<a id="traits"></a>

## Traits

[DatabaseRules](trait.DatabaseRules.md)  
The rules that query the database: [`Rule::unique`](trait.DatabaseRules.md#tymethod.unique "associated function laravel::validation::DatabaseRules::unique") and [`Rule::exists`](trait.DatabaseRules.md#tymethod.exists "associated function laravel::validation::DatabaseRules::exists") for a model’s column, and [`Rule::unique_in`](trait.DatabaseRules.md#tymethod.unique_in "associated function laravel::validation::DatabaseRules::unique_in") and [`Rule::exists_in`](trait.DatabaseRules.md#tymethod.exists_in "associated function laravel::validation::DatabaseRules::exists_in") for a table without a model. The prelude imports this trait.

[FromInput](trait.FromInput.md)  
A type that request input decodes into: text, a number, a `bool`, a `Decimal`, a date or time, a `Uuid` or `Ulid`, an IP address, a `Password`, an `UploadedFile`, a `serde_json::Value`, a struct that derives [`Validate`](trait.Validate.md "trait laravel::validation::Validate"), an enum or struct that derives `Enum` or `Newtype`, or an `Option`, `Sometimes`, `Box`, `Vec`, set, or map of those.

[IntoRules](trait.IntoRules.md)  
The rules for one field, in a form that [`Rules::field`](struct.Rules.md#method.field "method laravel::validation::Rules::field") and [`Rules::each_value`](struct.Rules.md#method.each_value "method laravel::validation::Rules::each_value") accept.

[Validate](trait.Validate.md)  
The rules an input type declares, validated against the decoded value.

[ValidatesRequest](trait.ValidatesRequest.md)  
An input type that a request may submit: who may submit it, and the rules to validate it with.

[ValidationRule](trait.ValidationRule.md)  
A custom validation rule, written by an application or package.

<a id="types"></a>

## Type Aliases

[InputObject](type.InputObject.md)  
A map of submitted request fields to their [`InputValue`](enum.InputValue.md "enum laravel::validation::InputValue")s, preserving insertion order.

<a id="derives"></a>

## Derive Macros

[Validate](derive.Validate.md)  
Derives [`Validate`](trait.Validate.md "trait laravel::validation::Validate") from `#[validate(..)]` attributes on a named struct’s fields.
