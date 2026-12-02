> Laravel Rust 0.1.4 · `laravel::head::schema::BlogPosting` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/schema/struct.BlogPosting.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

[laravel](../../index.md)::[head](../index.md)::[schema](index.md)

# Struct BlogPosting 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

``` rust
pub struct BlogPosting(/* private fields */);
```

A blog post: `BlogPosting`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl BlogPosting`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

#### `pub fn new() -> BlogPosting`

An empty `BlogPosting`.

<a id="method.set"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

#### `pub fn set(self, property: &str, value: impl Serialize) -> BlogPosting`

Sets any other property, as [`Thing::set`](struct.Thing.md#method.set "method laravel::head::schema::Thing::set") does.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the value can’t serialize to JSON.

<a id="impl-BlogPosting-1"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#230)

### `impl BlogPosting`

<a id="method.headline"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#230)

#### `pub fn headline(self, value: impl Into<String>) -> BlogPosting`

Set `headline`.

<a id="method.description"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#230)

#### `pub fn description(self, value: impl Into<String>) -> BlogPosting`

Set `description`.

<a id="method.image"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#230)

#### `pub fn image(self, value: impl Into<String>) -> BlogPosting`

Set `image`.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#230)

#### `pub fn url(self, value: impl Into<String>) -> BlogPosting`

Set `url`.

<a id="impl-BlogPosting-2"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#266)

### `impl BlogPosting`

<a id="method.author"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#266)

#### `pub fn author(self, author: Person) -> BlogPosting`

Sets `author`.

<a id="method.publisher"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#266)

#### `pub fn publisher(self, publisher: Organization) -> BlogPosting`

Sets `publisher`.

<a id="method.date_published"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#266)

#### `pub fn date_published(self, date: impl Into<Timestamp>) -> BlogPosting`

Sets `datePublished`, in RFC 3339 format.

<a id="method.date_modified"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#266)

#### `pub fn date_modified(self, date: impl Into<Timestamp>) -> BlogPosting`

Sets `dateModified`, in RFC 3339 format.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl Clone for BlogPosting`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

#### `fn clone(&self) -> BlogPosting`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl Debug for BlogPosting`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl Default for BlogPosting`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

#### `fn default() -> BlogPosting`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-PartialEq-for-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl PartialEq for BlogPosting`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

#### `fn eq(&self, other: &BlogPosting) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-Schema-for-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl Schema for BlogPosting`

<a id="method.schema_type"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

#### `fn schema_type(&self) -> &str`

The schema.org type, such as `JobPosting`.

<a id="impl-Serialize-for-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl Serialize for BlogPosting`

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)

<a id="impl-StructuralPartialEq-for-BlogPosting"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/schema.rs#188)

### `impl StructuralPartialEq for BlogPosting`
