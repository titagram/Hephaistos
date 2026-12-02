> Laravel Rust 0.1.4 · `laravel::head::Link` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.Link.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#322)

[laravel](../index.md)::[head](index.md)

# Struct Link 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#322)

``` rust
pub struct Link { /* private fields */ }
```

A `<link>` tag, for links without a method of their own.

``` rust
use laravel::head::{Head, Link};

let head = Head::new().link(
    Link::new("search", "/opensearch.xml").attr("type", "application/opensearchdescription+xml"),
);
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Link"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#335)

### `impl Link`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#338)

#### `pub fn new(rel: impl Into<String>, href: impl Into<String>) -> Link`

Creates a `<link rel=".." href="..">` tag. A `canonical` link’s relative URL, such as `/about`, resolves against the request’s origin, as [`url::to`](../url/fn.to.md "fn laravel::url::to") does.

<a id="method.attr"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#361)

#### `pub fn attr(self, name: &str, value: impl Into<String>) -> Link`

Adds an attribute, such as `type` or `sizes`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the name can’t be an HTML attribute name, such as a name with a space, a quote, `=`, `/`, or `>`.

<a id="method.flag"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#372)

#### `pub fn flag(self, name: &str) -> Link`

Adds an attribute without a value, such as `crossorigin`.

<a id="panics-1"></a>

##### [§](#panics-1)Panics

Panics when the name can’t be an HTML attribute name, as with [`attr`](#method.attr "method laravel::head::Link::attr").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Link"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#320)

### `impl Clone for Link`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#320)

#### `fn clone(&self) -> Link`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Link"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#320)

### `impl Debug for Link`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#320)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Link"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#320)

### `impl Eq for Link`

<a id="impl-PartialEq-for-Link"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#320)

### `impl PartialEq for Link`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#320)

#### `fn eq(&self, other: &Link) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Link"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#320)

### `impl StructuralPartialEq for Link`
