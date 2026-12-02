> Laravel Rust 0.1.4 · `laravel::cookie::SameSite` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cookie/enum.SameSite.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#7)

[laravel](../index.md)::[cookie](index.md)

# Enum SameSite 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#7)

``` rust
pub enum SameSite {
    Lax,
    Strict,
    None,
}
```

The `SameSite` attribute of a cookie.

<a id="variants"></a>

## Variants

<a id="variant.Lax"></a>

### Lax

The browser sends the cookie with top-level navigations from other sites.

<a id="variant.Strict"></a>

### Strict

The browser sends the cookie only with requests from the same site.

<a id="variant.None"></a>

### None

The browser sends the cookie with every request, including requests from other sites. Browsers reject a cookie with this value unless it’s [`secure`](struct.Cookie.md#method.secure "method laravel::cookie::Cookie::secure").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SameSite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

### `impl Clone for SameSite`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

#### `fn clone(&self) -> SameSite`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-SameSite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

### `impl Copy for SameSite`

<a id="impl-Debug-for-SameSite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

### `impl Debug for SameSite`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SameSite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

### `impl Default for SameSite`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

#### `fn default() -> SameSite`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-SameSite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

### `impl Eq for SameSite`

<a id="impl-FromStr-for-SameSite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#28)

### `impl FromStr for SameSite`

<a id="associatedtype.Err"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#29)

#### `type Err = UnknownValue`

The associated error which can be returned from parsing.

<a id="method.from_str"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#31)

#### `fn from_str(value: &str) -> Result<SameSite, <SameSite as FromStr>::Err>`

Parses a string `s` to return a value of this type. [Read more](https://doc.rust-lang.org/nightly/core/str/traits/trait.FromStr.html#tymethod.from_str)

<a id="impl-PartialEq-for-SameSite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

### `impl PartialEq for SameSite`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

#### `fn eq(&self, other: &SameSite) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-SameSite"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/cookie/same_site.rs#6)

### `impl StructuralPartialEq for SameSite`
