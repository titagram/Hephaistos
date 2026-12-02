> Laravel Rust 0.1.4 · `laravel::validation::ValidatesRequest` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/trait.ValidatesRequest.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#624)

[laravel](../index.md)::[validation](index.md)

# Trait ValidatesRequest 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#624)

``` rust
pub trait ValidatesRequest: Validate {
    // Required method
    fn authorize(
        request: &Request,
    ) -> impl Future<Output = Result<bool, Error>> + Send;

    // Provided method
    fn rules(
        &self,
        request: &Request,
        rules: Rules,
    ) -> impl Future<Output = Result<Rules, Error>> + Send { ... }
}
```

An input type that a request may submit: who may submit it, and the rules to validate it with.

[`Valid`](../prelude/struct.Valid.md "struct laravel::validation::Valid"), [`ValidRequest`](struct.ValidRequest.md "struct laravel::validation::ValidRequest"), and [`Request::validate`](../http/struct.Request.md#method.validate "method laravel::http::Request::validate") require this trait. The derive implements it from one of these attributes on the type:

- `#[validate(anyone)]` lets any request submit the input.
- `#[validate(authenticated)]` lets any logged-in user submit the input. A guest gets the same response that [`Authenticate`](../auth/struct.Authenticate.md "struct laravel::auth::Authenticate") gives: a redirect to the login page, or a `401`.
- `#[validate(authorize(PostPolicy::update, route("post")))]` calls a [policy](../auth/attr.policy.md "attr laravel::auth::policy") method with the records that the route parameters name.

[`authorize`](#tymethod.authorize "associated function laravel::validation::ValidatesRequest::authorize") runs first, and when it returns `false`, the request fails with a `403`. Then the request decodes into `Self`, and [`rules`](#method.rules "method laravel::validation::ValidatesRequest::rules") receives `&self` and the declared rules and returns the rules to validate with.

``` rust
use laravel::http::Request;
use laravel::validation::{Rules, Validate, ValidatesRequest};

#[derive(serde::Deserialize, Validate)]
struct UpdateTeam {
    #[validate(required, max_length(255))]
    name: String,
}

impl ValidatesRequest for UpdateTeam {
    async fn authorize(request: &Request) -> laravel::Result<bool> {
        Ok(request.bearer_token().is_some())
    }

    async fn rules(&self, request: &Request, rules: Rules) -> laravel::Result<Rules> {
        let reserved = request.route("team").unwrap_or_default().to_owned();

        Ok(rules.field("name", [laravel::validation::Rule::not_one_of([reserved])]))
    }
}
```

A handler can’t validate a type that doesn’t implement this trait, so no input type skips `authorize` by accident:

[ⓘ](trait.ValidatesRequest.md)

``` rust
use laravel::validation::{Valid, Validate};

#[derive(serde::Deserialize, Validate)]
struct Contact {
    #[validate(required)]
    message: String,
}

async fn store(Valid(contact): Valid<Contact>) -> String {
    contact.message
}
```

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.authorize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#630)

#### `fn authorize( request: &Request, ) -> impl Future<Output = Result<bool, Error>> + Send`

Returns whether the request may submit this input. It runs before decoding and validation.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the check can’t run, such as when the user can’t be loaded.

<a id="provided-methods"></a>

## Provided Methods

<a id="method.rules"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#640)

#### `fn rules( &self, request: &Request, rules: Rules, ) -> impl Future<Output = Result<Rules, Error>> + Send`

Returns the rules to validate the decoded input with, given the declared rules. The default implementation returns the declared rules unchanged. Laravel checks the returned rules only when every field decoded. When a field fails, `self` holds a stand-in value for it, and Laravel uses the returned rules only to keep `Password` fields out of the old input.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when the rules can’t be built, such as when a database lookup fails.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
