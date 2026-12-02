> Laravel Rust 0.1.4 · `laravel::head::schema::WebSite` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/schema/struct.WebSite.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

[laravel](../../index.md)::[head](../index.md)::[schema](index.md)

# Struct WebSite 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

``` rust
pub struct WebSite(/* private fields */);
```

A website: `WebSite`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl WebSite`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

#### `pub fn new() -> WebSite`

An empty `WebSite`.

<a id="method.set"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

#### `pub fn set(self, property: &str, value: impl Serialize) -> WebSite`

Sets any other property, as [`Thing::set`](struct.Thing.md#method.set "method laravel::head::schema::Thing::set") does.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the value can’t serialize to JSON.

<a id="impl-WebSite-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#237)

### `impl WebSite`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#237)

#### `pub fn name(self, value: impl Into<String>) -> WebSite`

Set `name`.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#237)

#### `pub fn url(self, value: impl Into<String>) -> WebSite`

Set `url`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl Clone for WebSite`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

#### `fn clone(&self) -> WebSite`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl Debug for WebSite`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl Default for WebSite`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

#### `fn default() -> WebSite`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-PartialEq-for-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl PartialEq for WebSite`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

#### `fn eq(&self, other: &WebSite) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Schema-for-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl Schema for WebSite`

<a id="method.schema_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

#### `fn schema_type(&self) -> &str`

The schema.org type, such as `JobPosting`.

<a id="impl-Serialize-for-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl Serialize for WebSite`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-WebSite"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#223)

### `impl StructuralPartialEq for WebSite`
