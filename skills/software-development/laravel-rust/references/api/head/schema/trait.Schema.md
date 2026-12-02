> Laravel Rust 0.1.4 · `laravel::head::schema::Schema` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/schema/trait.Schema.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#45)

[laravel](../../index.md)::[head](../index.md)::[schema](index.md)

# Trait Schema 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#45)

``` rust
pub trait Schema: Serialize {
    // Required method
    fn schema_type(&self) -> &str;
}
```

A JSON-LD value with a schema.org type. Implement `Schema` for a `Serialize` struct to add a type of your own. The head adds `@context` and `@type` to the struct’s properties.

Nested structs don’t get an `@type` of their own. Use [`Thing`](struct.Thing.md "struct laravel::head::schema::Thing") or a built-in type for a nested value that needs one.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.schema_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#47)

#### `fn schema_type(&self) -> &str`

The schema.org type, such as `JobPosting`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-Schema-for-%26T"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#50)

### impl\<T\> [Schema](trait.Schema.md) for [&amp;T](https://doc.rust-lang.org/nightly/std/primitive.reference.html)

where T: [Schema](trait.Schema.md) + ?[Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

<a id="method.schema_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#51)

#### `fn schema_type(&self) -> &str`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Schema-for-Article"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#183)

### `impl Schema for Article`

<a id="impl-Schema-for-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl Schema for BlogPosting`

<a id="impl-Schema-for-Brand"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#203)

### `impl Schema for Brand`

<a id="impl-Schema-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#395)

### `impl Schema for Breadcrumbs`

<a id="impl-Schema-for-Faq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#445)

### `impl Schema for Faq`

<a id="impl-Schema-for-Offer"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#198)

### `impl Schema for Offer`

<a id="impl-Schema-for-Organization"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#208)

### `impl Schema for Organization`

<a id="impl-Schema-for-Person"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#213)

### `impl Schema for Person`

<a id="impl-Schema-for-Product"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#193)

### `impl Schema for Product`

<a id="impl-Schema-for-Thing"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#120)

### `impl Schema for Thing`

<a id="impl-Schema-for-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl Schema for WebPage`

<a id="impl-Schema-for-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl Schema for WebSite`
