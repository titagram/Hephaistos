> Laravel Rust 0.1.4 · `laravel::head::schema::WebPage` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/schema/struct.WebPage.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

[laravel](../../index.md)::[head](../index.md)::[schema](index.md)

# Struct WebPage 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

``` rust
pub struct WebPage(/* private fields */);
```

A web page: `WebPage`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl WebPage`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

#### `pub fn new() -> WebPage`

An empty `WebPage`.

<a id="method.set"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

#### `pub fn set(self, property: &str, value: impl Serialize) -> WebPage`

Sets any other property, as [`Thing::set`](struct.Thing.md#method.set "method laravel::head::schema::Thing::set") does.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the value can’t serialize to JSON.

<a id="impl-WebPage-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#236)

### `impl WebPage`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#236)

#### `pub fn name(self, value: impl Into<String>) -> WebPage`

Set `name`.

<a id="method.description"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#236)

#### `pub fn description(self, value: impl Into<String>) -> WebPage`

Set `description`.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#236)

#### `pub fn url(self, value: impl Into<String>) -> WebPage`

Set `url`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl Clone for WebPage`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

#### `fn clone(&self) -> WebPage`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl Debug for WebPage`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl Default for WebPage`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

#### `fn default() -> WebPage`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-PartialEq-for-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl PartialEq for WebPage`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

#### `fn eq(&self, other: &WebPage) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Schema-for-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl Schema for WebPage`

<a id="method.schema_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

#### `fn schema_type(&self) -> &str`

The schema.org type, such as `JobPosting`.

<a id="impl-Serialize-for-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl Serialize for WebPage`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-WebPage"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#218)

### `impl StructuralPartialEq for WebPage`
