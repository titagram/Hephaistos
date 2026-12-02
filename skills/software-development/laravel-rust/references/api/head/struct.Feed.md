> Laravel Rust 0.1.4 · `laravel::head::Feed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/struct.Feed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#749)

[laravel](../index.md)::[head](index.md)

# Struct Feed 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#749)

``` rust
pub struct Feed { /* private fields */ }
```

An RSS or Atom feed, for [`Head::feed`](struct.Head.md#method.feed "method laravel::head::Head::feed").

``` rust
use laravel::head::{Feed, Head};

let head = Head::new().feed(Feed::atom("/feed.atom").title("Laravel Atom"));
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Feed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#755)

### `impl Feed`

<a id="method.rss"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#757)

#### `pub fn rss(href: impl Into<String>) -> Feed`

Creates a link to the RSS feed at `href`.

<a id="method.atom"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#766)

#### `pub fn atom(href: impl Into<String>) -> Feed`

Creates a link to the Atom feed at `href`.

<a id="method.title"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#775)

#### `pub fn title(self, title: impl Into<String>) -> Feed`

Sets the feed’s title.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Feed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#747)

### `impl Clone for Feed`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#747)

#### `fn clone(&self) -> Feed`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Feed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#747)

### `impl Debug for Feed`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#747)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Feed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#747)

### `impl Eq for Feed`

<a id="impl-PartialEq-for-Feed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#747)

### `impl PartialEq for Feed`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#747)

#### `fn eq(&self, other: &Feed) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Feed"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/head/element.rs#747)

### `impl StructuralPartialEq for Feed`
