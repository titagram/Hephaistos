> Laravel Rust 0.1.4 · `laravel::routing::Params` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.Params.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#42)

[laravel](../index.md)::[routing](index.md)

# Struct Params 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#42)

``` rust
pub struct Params<T>(pub T);
```

A handler argument that parses the route’s domain and path parameters into `T`.

`T` may be one value, a tuple in parameter order, or a deserializable struct whose fields name the parameters. Optional parameters may be `Option` fields or `Option` tuple elements, which are `None` when the request leaves the parameter out.

``` rust
use laravel::routing::Params;

pub async fn show(Params(id): Params<u64>) -> String {
    format!("User {id}")
}

pub async fn show_comment(Params((post, comment)): Params<(u64, u64)>) -> String {
    format!("Comment {comment} on post {post}")
}

// For `/archive/{year}/{month?}`...
pub async fn archive(Params((year, month)): Params<(u16, Option<u8>)>) -> String {
    format!("Archive for {year}, month {month:?}")
}
```

In a tuple, domain parameters come before path parameters.

A parameter that doesn’t parse, such as `/users/taylor` for a `u64`, responds with a `404`, because there’s no such page. Parameters that don’t fit `T` at all are a mistake in the route, so they respond with a `500`. That happens when the route has two parameters for one value, a struct field has no matching parameter, or a parameter is absent for a tuple element that isn’t an `Option`.

<a id="fields"></a>

## Tuple Fields

<a id="structfield.0"></a>

[§](#structfield.0)`0: T`

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Params](../prelude/struct.Params.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

#### `fn clone(&self) -> Params<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

### impl\<T\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Params](../prelude/struct.Params.md)\<T\>

where T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

<a id="impl-Debug-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Params](../prelude/struct.Params.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [Params](../prelude/struct.Params.md)\<T\>

where T: [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html),

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

#### `fn default() -> Params<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#86)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Params](../prelude/struct.Params.md)\<T\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#87)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#89)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-DerefMut-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#94)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [Params](../prelude/struct.Params.md)\<T\>

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#95)

#### `fn deref_mut(&mut self) -> &mut T`

Mutably dereferences the value.

<a id="impl-Eq-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

### impl\<T\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [Params](../prelude/struct.Params.md)\<T\>

where T: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-FromRequestParts%3CS%3E-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#44)

### impl\<T, S\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Params](../prelude/struct.Params.md)\<T\>

where T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#49)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#51)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<Params<T>, <Params<T> as FromRequestParts<S>>::Rejection>`

Perform the extraction.

<a id="impl-Hash-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

### impl\<T\> [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html) for [Params](../prelude/struct.Params.md)\<T\>

where T: [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html),

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Params](../prelude/struct.Params.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

#### `fn eq(&self, other: &Params<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Params%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/params.rs#41)

### impl\<T\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [Params](../prelude/struct.Params.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),
