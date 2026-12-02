> Laravel Rust 0.1.4 · `laravel::routing::RouteModel` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/trait.RouteModel.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#44)

[laravel](../index.md)::[routing](index.md)

# Trait RouteModel 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#44)

``` rust
pub trait RouteModel:
    Clone
    + Send
    + Sync
    + 'static {
    type Key: DeserializeOwned + Send + 'static;

    const PARAMETER: &'static str;

    // Required method
    fn find(
        key: Self::Key,
    ) -> impl Future<Output = Result<Option<Self>, Error>> + Send;
}
```

A record that a route parameter names, such as the post in `/posts/{post}`.

Implement this trait to take the record as a handler argument with [`Bound`](struct.Bound.md "struct laravel::routing::Bound"), or to find it with [`Request::model`](../http/struct.Request.md#method.model "method laravel::http::Request::model"). `#[model]` implements it for database models. For other types, implement it yourself:

``` rust
use laravel::routing::{Bound, RouteModel};

impl RouteModel for Post {
    const PARAMETER: &'static str = "post";
    type Key = i64;

    async fn find(id: i64) -> laravel::Result<Option<Self>> {
        laravel::resolve::<Posts>().await?.find(id).await
    }
}

// GET /posts/{post}
pub async fn show(Bound(post): Bound<Post>) -> String {
    post.title
}
```

A request finds each record once. [`Bound`](struct.Bound.md "struct laravel::routing::Bound"), `Request::model`, and a form type’s [`authorize`](../validation/trait.ValidatesRequest.md#tymethod.authorize "associated function laravel::validation::ValidatesRequest::authorize") share the record that whichever runs first finds.

<a id="required-associated-consts"></a>

## Required Associated Constants

<a id="associatedconstant.PARAMETER"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#47)

#### `const PARAMETER: &'static str`

The route parameter that [`Bound`](struct.Bound.md "struct laravel::routing::Bound") finds the record by, such as `"post"` for `/posts/{post}`.

<a id="required-associated-types"></a>

## Required Associated Types

<a id="associatedtype.Key"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#50)

#### `type Key: DeserializeOwned + Send + 'static`

The type of the parameter’s value, such as `i64` or `String`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.find"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#57)

#### `fn find( key: Self::Key, ) -> impl Future<Output = Result<Option<Self>, Error>> + Send`

The record with this key, or `None` when no record has it.

<a id="errors"></a>

##### [§](#errors)Errors

Fails when the record can’t be looked up, such as when the database is down.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
