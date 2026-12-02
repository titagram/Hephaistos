> Laravel Rust 0.1.4 · `laravel::head::schema::Breadcrumbs` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/schema/struct.Breadcrumbs.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#363)

[laravel](../../index.md)::[head](../index.md)::[schema](index.md)

# Struct Breadcrumbs 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#363)

``` rust
pub struct Breadcrumbs { /* private fields */ }
```

A breadcrumb trail, which serializes as `BreadcrumbList`. Items are numbered in the order you add them.

``` rust
use laravel::head::schema::Breadcrumbs;

let trail = Breadcrumbs::new()
    .item("Home", "https://example.com")
    .item("Shop", "https://example.com/shop");
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#367)

### `impl Breadcrumbs`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#369)

#### `pub fn new() -> Breadcrumbs`

Creates an empty trail.

<a id="method.item"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#374)

#### `pub fn item( self, name: impl Into<String>, url: impl Into<String>, ) -> Breadcrumbs`

Adds a page to the end of the trail.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

### `impl Clone for Breadcrumbs`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

#### `fn clone(&self) -> Breadcrumbs`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

### `impl Debug for Breadcrumbs`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

### `impl Default for Breadcrumbs`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

#### `fn default() -> Breadcrumbs`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

### `impl Eq for Breadcrumbs`

<a id="impl-PartialEq-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

### `impl PartialEq for Breadcrumbs`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

#### `fn eq(&self, other: &Breadcrumbs) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Schema-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#395)

### `impl Schema for Breadcrumbs`

<a id="method.schema_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#396)

#### `fn schema_type(&self) -> &str`

The schema.org type, such as `JobPosting`.

<a id="impl-Serialize-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#380)

### `impl Serialize for Breadcrumbs`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#381)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-Breadcrumbs"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#361)

### `impl StructuralPartialEq for Breadcrumbs`
