> Laravel Rust 0.1.4 · `laravel::view::DataLayers` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/view/struct.DataLayers.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#228)

[laravel](../index.md)::[view](index.md)

# Struct DataLayers 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#228)

``` rust
#[non_exhaustive]pub struct DataLayers<'a> {
    pub shared: &'a Map<String, Value>,
    pub request: &'a Map<String, Value>,
    pub view: &'a Map<String, Value>,
    pub markup: &'a [(String, Html)],
}
```

A view’s data in layers, as [`Template::data_layers`](struct.Template.md#method.data_layers "method laravel::view::Template::data_layers") returns it.

<a id="fields"></a>

## Fields (Non-exhaustive)

Non-exhaustive structs could have additional fields added in future. Therefore, non-exhaustive structs cannot be constructed in external crates using the traditional `Struct { .. }` syntax; cannot be matched against without a wildcard `..`; and struct update syntax will not work.

<a id="structfield.shared"></a>

[§](#structfield.shared)`shared: &'a `[<code>Map</code>](https://docs.rs/serde_json/1.0.151/x86_64-unknown-linux-gnu/serde_json/map/struct.Map.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)`>`

The data the application shares with every view.

<a id="structfield.request"></a>

[§](#structfield.request)`request: &'a `[<code>Map</code>](https://docs.rs/serde_json/1.0.151/x86_64-unknown-linux-gnu/serde_json/map/struct.Map.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)`>`

The data shared with the views of this request.

<a id="structfield.view"></a>

[§](#structfield.view)`view: &'a `[<code>Map</code>](https://docs.rs/serde_json/1.0.151/x86_64-unknown-linux-gnu/serde_json/map/struct.Map.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>Value</code>](https://docs.rs/laravel-rust/0.1.4/laravel/db/sqlx/types/enum.JsonValue.html)`>`

The view’s own data.

<a id="structfield.markup"></a>

[§](#structfield.markup)`markup: &'a [(`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`, `[<code>Html</code>](struct.Html.md)`)]`

Markup to display unescaped. It replaces data with the same names in every layer above.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#226)

### impl\<'a\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [DataLayers](struct.DataLayers.md)\<'a\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#226)

#### `fn clone(&self) -> DataLayers<'a>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#226)

### impl\<'a\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [DataLayers](struct.DataLayers.md)\<'a\>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#226)

### impl\<'a\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [DataLayers](struct.DataLayers.md)\<'a\>

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/view/engine.rs#226)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
