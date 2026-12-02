> Laravel Rust 0.1.4 · `laravel::head::AssertableHead` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.AssertableHead.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#21)

[laravel](../index.md)::[head](index.md)

# Struct AssertableHead 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#21)

``` rust
pub struct AssertableHead { /* private fields */ }
```

The `<title>`, `<meta>`, `<link>`, and JSON-LD tags of a response’s head, from [`TestResponse::assert_head`](../testing/struct.TestResponse.md#method.assert_head).

[`has`](#method.has "method laravel::head::AssertableHead::has") and [`missing`](#method.missing "method laravel::head::AssertableHead::missing") find tags by key. A tag matches a key in any of these cases:

- The tag’s `data-inertia` key is the key.
- The tag is the `<title>` and the key is `title`.
- The tag is a `<meta>` whose `name` or `property` is the key.
- The tag is a `<link>` whose `rel` is the key.

So keys such as `robots`, `og:title`, and `canonical` work for both plain views and Inertia pages.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-AssertableHead"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#57)

### `impl AssertableHead`

<a id="method.title"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#64)

#### `pub fn title(self, expected: &str) -> AssertableHead`

Asserts that the head has exactly one `<title>`, with this text.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the assertion fails.

<a id="method.meta"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#85)

#### `pub fn meta(self, name: &str, content: &str) -> AssertableHead`

Asserts that the head has a `<meta>` tag with this `name` or `property` and this content.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the assertion fails.

<a id="method.link"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#104)

#### `pub fn link(self, rel: &str, href: &str) -> AssertableHead`

Asserts that the head has a `<link>` tag with this `rel` and URL.

<a id="panics-2"></a>

##### [§](#panics-2)Panics

Panics when the assertion fails.

<a id="method.schema"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#118)

#### `pub fn schema(self, schema_type: &str) -> AssertableHead`

Asserts that the head has a JSON-LD schema with this `@type`, such as `Product`.

<a id="panics-3"></a>

##### [§](#panics-3)Panics

Panics when the assertion fails.

<a id="method.has"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#133)

#### `pub fn has(self, key: &str) -> AssertableHead`

Asserts that a tag matches the key. [`AssertableHead`](struct.AssertableHead.md "struct laravel::head::AssertableHead") describes how keys match.

<a id="panics-4"></a>

##### [§](#panics-4)Panics

Panics when the assertion fails.

<a id="method.missing"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#148)

#### `pub fn missing(self, key: &str) -> AssertableHead`

Asserts that no tag matches the key. [`AssertableHead`](struct.AssertableHead.md "struct laravel::head::AssertableHead") describes how keys match.

<a id="panics-5"></a>

##### [§](#panics-5)Panics

Panics when the assertion fails.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-AssertableHeadInternals-for-AssertableHead"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#170)

### `impl AssertableHeadInternals for AssertableHead`

<a id="method.from_markup"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#171)

#### `fn from_markup(markup: &str) -> AssertableHead`

Reads the head of an HTML document, or a list of head elements such as an Inertia page’s.

<a id="impl-Debug-for-AssertableHead"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#20)

### `impl Debug for AssertableHead`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/testing.rs#20)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
