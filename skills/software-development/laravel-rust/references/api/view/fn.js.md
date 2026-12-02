> Laravel Rust 0.1.4 · `laravel::view::js` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/fn.js.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#637)

[laravel](../index.md)::[view](index.md)

# Function js 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/mod.rs#637)

``` rust
pub fn js(value: impl Serialize) -> Result<Html, Error>
```

Converts a value into a JavaScript expression that is safe in a `<script>` and in any attribute with either quote style, such as Alpine’s `x-data`. In templates, the `js` filter does the same.

``` rust
let data = laravel::view::js(["Taylor", "<b>"])?;

assert_eq!(data.as_str(), r#"JSON.parse(`[\u0022Taylor\u0022,\u0022\u003Cb\u003E\u0022]`)"#);
```

<a id="errors"></a>

## [§](#errors)Errors

Fails with a `500` when the value can’t be serialized as JSON.
