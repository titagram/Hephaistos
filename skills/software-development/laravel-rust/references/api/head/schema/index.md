> Laravel Rust 0.1.4 · `laravel::head::schema` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/schema/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#7)

[laravel](../../index.md)::[head](../index.md)

# Module schema 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/mod.rs#7)

JSON-LD structured data, added to a head with [`Head::schema`](../struct.Head.md#method.schema "method laravel::head::Head::schema").

The built-in types cover common schema.org types. [`Thing`](struct.Thing.md "struct laravel::head::schema::Thing") builds any other type one property at a time, and any `Serialize` struct that implements [`Schema`](trait.Schema.md "trait laravel::head::schema::Schema") becomes a type of its own:

``` rust
use laravel::head::Head;
use laravel::head::schema::{Availability, Offer, Product, Schema, Thing};

#[derive(serde::Serialize)]
#[serde(rename_all = "camelCase")]
struct JobPosting {
    title: String,
}

impl Schema for JobPosting {
    fn schema_type(&self) -> &str {
        "JobPosting"
    }
}

let head = Head::new()
    .schema(Product::new().name("Shoes").offers(Offer::new().price(49.99).currency("USD").availability(Availability::InStock)))
    .schema(Thing::new("Recipe").set("name", "Pancakes"))
    .schema(JobPosting { title: "Rust developer".into() });
```

A schema with an empty `@type`, or with a null or empty value at any depth, is invalid. In debug mode, rendering the head fails with the schema’s type and the path of the bad value. Otherwise, the head logs a warning and leaves the schema out.

<a id="structs"></a>

## Structs

[Article](struct.Article.md)  
A news or blog article: `Article`.

[BlogPosting](struct.BlogPosting.md)  
A blog post: `BlogPosting`.

[Brand](struct.Brand.md)  
A product’s brand: `Brand`.

[Breadcrumbs](struct.Breadcrumbs.md)  
A breadcrumb trail, which serializes as `BreadcrumbList`. Items are numbered in the order you add them.

[Faq](struct.Faq.md)  
Frequently asked questions and their answers, which serialize as `FAQPage`.

[Offer](struct.Offer.md)  
An offer to sell a product: `Offer`.

[Organization](struct.Organization.md)  
A company or other organization: `Organization`.

[Person](struct.Person.md)  
A person: `Person`.

[Product](struct.Product.md)  
A product for sale: `Product`.

[Thing](struct.Thing.md)  
Any schema.org type, built one property at a time:

[WebPage](struct.WebPage.md)  
A web page: `WebPage`.

[WebSite](struct.WebSite.md)  
A website: `WebSite`.

<a id="enums"></a>

## Enums

[Availability](enum.Availability.md)  
An offer’s availability. It serializes as its schema.org URL, such as `https://schema.org/InStock`.

<a id="traits"></a>

## Traits

[Schema](trait.Schema.md)  
A JSON-LD value with a schema.org type. Implement `Schema` for a `Serialize` struct to add a type of your own. The head adds `@context` and `@type` to the struct’s properties.
