> Laravel Rust 0.1.4 · `laravel::validation::FromInput` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/validation/trait.FromInput.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#560)

[laravel](../index.md)::[validation](index.md)

# Trait FromInput 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#560)

``` rust
pub trait FromInput: DeserializeOwned + Project { }
```

A type that request input decodes into: text, a number, a `bool`, a `Decimal`, a date or time, a `Uuid` or `Ulid`, an IP address, a `Password`, an `UploadedFile`, a `serde_json::Value`, a struct that derives [`Validate`](trait.Validate.md "trait laravel::validation::Validate"), an enum or struct that derives `Enum` or `Newtype`, or an `Option`, `Sometimes`, `Box`, `Vec`, set, or map of those.

[`Request::parse`](../http/struct.Request.md#method.parse "method laravel::http::Request::parse"), [`Request::json`](../http/struct.Request.md#method.json "method laravel::http::Request::json"), and the [`Json`](../http/struct.Json.md "struct laravel::http::Json") extractor require it. Every type above implements it, so you never implement it yourself.

``` rust
#[derive(serde::Deserialize, laravel::validation::Validate)]
struct Item {
    sku: String,
}

async fn import(request: laravel::http::Request) -> laravel::Result<String> {
    let items: Vec<Item> = request.json()?;
    Ok(format!("{} items", items.len()))
}
```

A type outside that set, such as a tuple, doesn’t compile:

[ⓘ](trait.FromInput.md)

``` rust
async fn store(request: laravel::http::Request) -> laravel::Result<()> {
    let (name, age): (String, u32) = request.json()?;
    Ok(())
}
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-FromInput-for-T"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/mod.rs#562)

### impl\<T\> [FromInput](trait.FromInput.md) for T

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Project](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/validation/decoded/trait.Project.html),
