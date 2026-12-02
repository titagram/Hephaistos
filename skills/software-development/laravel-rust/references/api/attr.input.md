> Laravel Rust 0.1.4 · `laravel::input` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/attr.input.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#43)

[laravel](index.md)

# Attribute Macro input 

[Source](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#43)

``` rust
#[input]
```

Declare a struct that a request fills.

The struct derives `Deserialize` and [`Validate`](validation/trait.Validate.md "trait laravel::validation::Validate"). With `fills = Model`, it also derives [`Fill`](model/trait.Fill.md "trait laravel::model::Fill") with `#[fills(Model)]`. Each [`Sometimes`](validation/enum.Sometimes.md "enum laravel::validation::Sometimes") field gets `#[serde(default)]`, so deserializers outside the framework, such as `serde_json`, also decode a missing field as `Missing`. The struct’s other attributes stay as written.

``` rust
use laravel::validation::{Sometimes, Valid};

#[laravel::input]
#[validate(anyone)]
pub struct EditProfile {
    #[validate(required, max_length(255))]
    pub name: Sometimes<String>,
    #[validate(max_length(1000))]
    pub bio: Sometimes<Option<String>>,
}

async fn update(Valid(input): Valid<EditProfile>) -> &'static str {
    if input.bio.is_null() { "Removed the bio" } else { "Saved" }
}

let input: EditProfile = serde_json::from_str(r#"{"bio": null}"#).unwrap();
assert!(input.name.is_missing());
assert!(input.bio.is_null());
```
