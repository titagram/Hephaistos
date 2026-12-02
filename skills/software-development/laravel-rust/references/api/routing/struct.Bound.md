> Laravel Rust 0.1.4 · `laravel::routing::Bound` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/routing/struct.Bound.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#102)

[laravel](../index.md)::[routing](index.md)

# Struct Bound 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#102)

``` rust
pub struct Bound<T>(pub T);
```

A handler argument that holds the record named by the route’s [`RouteModel::PARAMETER`](trait.RouteModel.md#associatedconstant.PARAMETER "associated constant laravel::routing::RouteModel::PARAMETER"). It dereferences to the record.

A key that doesn’t parse, such as `/posts/laravel` for an `i64` key, responds with a `404`, and so does a key that names no record. An error from [`RouteModel::find`](trait.RouteModel.md#tymethod.find "associated function laravel::routing::RouteModel::find") becomes the response.

<a id="fields"></a>

## Tuple Fields

<a id="structfield.0"></a>

[§](#structfield.0)`0: T`

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Bound](struct.Bound.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

#### `fn clone(&self) -> Bound<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

### impl\<T\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Bound](struct.Bound.md)\<T\>

where T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html),

<a id="impl-Debug-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Bound](struct.Bound.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [Bound](struct.Bound.md)\<T\>

where T: [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html),

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

#### `fn default() -> Bound<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#112)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Bound](struct.Bound.md)\<T\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#113)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#115)

#### `fn deref(&self) -> &T`

Dereferences the value.

<a id="impl-DerefMut-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#120)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [Bound](struct.Bound.md)\<T\>

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#121)

#### `fn deref_mut(&mut self) -> &mut T`

Mutably dereferences the value.

<a id="impl-Eq-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

### impl\<T\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [Bound](struct.Bound.md)\<T\>

where T: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html),

<a id="impl-FromRequestParts%3CS%3E-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#104)

### impl\<T, S\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Bound](struct.Bound.md)\<T\>

where T: [RouteModel](trait.RouteModel.md), S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#105)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#107)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<Bound<T>, Error>`

Perform the extraction.

<a id="impl-Hash-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

### impl\<T\> [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html) for [Bound](struct.Bound.md)\<T\>

where T: [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html),

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Bound](struct.Bound.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

#### `fn eq(&self, other: &Bound<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Bound%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/routing/model.rs#101)

### impl\<T\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [Bound](struct.Bound.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html),
