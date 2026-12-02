> Laravel Rust 0.1.4 · `laravel::config::cors::Allowed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/cors/enum.Allowed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#75)

[laravel](../../index.md)::[config](../index.md)::[cors](index.md)

# Enum Allowed 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#75)

``` rust
pub enum Allowed<T> {
    Any,
    Only(Vec<T>),
}
```

The values a CORS setting allows: any value, or only the given values.

<a id="variants"></a>

## Variants

<a id="variant.Any"></a>

### Any

Allows any value. When [`Cors::credentials`](struct.Cors.md#structfield.credentials "field laravel::config::cors::Cors::credentials") is `true`, the response echoes the request’s own origin, method, or headers instead of a wildcard, because browsers reject a wildcard alongside credentials.

<a id="variant.Only"></a>

### Only([Vec](https://doc.rust-lang.org/nightly/alloc/vec/struct.Vec.html)\<T\>)

Allows only these values.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Allowed%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#84)

### impl\<T\> [Allowed](enum.Allowed.md)\<T\>

<a id="method.only"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#94)

#### `pub fn only<I, S>(values: I) -> Allowed<T>`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<T\> + [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html), \<S as [TryInto](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html)\<T\>\>::[Error](https://doc.rust-lang.org/nightly/core/convert/trait.TryInto.html#associatedtype.Error): [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

Returns an [`Allowed::Only`](#variant.Only "variant laravel::config::cors::Allowed::Only") that holds these values, converted to `T`, such as `Allowed::only(["https://app.example.com"])`.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when a value isn’t valid, such as a header name with a space. Config files run when the application starts, so this panic happens at startup, not while the application serves requests.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Allowed%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#74)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Allowed](enum.Allowed.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#74)

#### `fn clone(&self) -> Allowed<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Allowed%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#74)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Allowed](enum.Allowed.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#74)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Eq-for-Allowed%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#74)

### impl\<T\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [Allowed](enum.Allowed.md)\<T\>

where T: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-PartialEq-for-Allowed%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#74)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Allowed](enum.Allowed.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#74)

#### `fn eq(&self, other: &Allowed<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Allowed%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/cors.rs#74)

### impl\<T\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [Allowed](enum.Allowed.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),
