> Laravel Rust 0.1.4 · `laravel::cookie::Removal` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cookie/struct.Removal.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#121)

[laravel](../index.md)::[cookie](index.md)

# Struct Removal 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#121)

``` rust
pub struct Removal(/* private fields */);
```

The cookie that [`without_cookie`](../http/struct.Response.md#method.without_cookie) removes.

A removal is either a name, which uses the default path and domain, or a [`Cookie`](struct.Cookie.md "struct laravel::cookie::Cookie") with the path and domain that it was set with. [`with_cookie`](../http/struct.Response.md#method.with_cookie) needs a value, so a bare name doesn’t compile there:

[ⓘ](struct.Removal.md)

``` rust
laravel::http::Response::new("Saved").with_cookie("theme");
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Removal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#119)

### `impl Clone for Removal`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#119)

#### `fn clone(&self) -> Removal`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Removal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#119)

### `impl Debug for Removal`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#119)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-From%3C%26String%3E-for-Removal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#135)

### `impl From<&String> for Removal`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#136)

#### `fn from(name: &String) -> Removal`

Converts to this type from the input type.

<a id="impl-From%3C%26str%3E-for-Removal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#123)

### `impl From<&str> for Removal`

<a id="method.from-1"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#124)

#### `fn from(name: &str) -> Removal`

Converts to this type from the input type.

<a id="impl-From%3CCookie%3E-for-Removal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#141)

### `impl From<Cookie> for Removal`

<a id="method.from-2"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#142)

#### `fn from(cookie: Cookie) -> Removal`

Converts to this type from the input type.

<a id="impl-From%3CRemoval%3E-for-Cookie"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#149)

### `impl From<Removal> for Cookie`

Converts the removal into an expired cookie, which makes the browser delete its copy.

<a id="method.from-3"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#150)

#### `fn from(removal: Removal) -> Cookie`

Converts to this type from the input type.

<a id="impl-From%3CString%3E-for-Removal"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#129)

### `impl From<String> for Removal`

<a id="method.from-4"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/builder.rs#130)

#### `fn from(name: String) -> Removal`

Converts to this type from the input type.
