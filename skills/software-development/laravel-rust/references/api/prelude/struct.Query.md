> Laravel Rust 0.1.4 · `laravel::prelude::Query` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/prelude/struct.Query.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#78)

[laravel](../index.md)::[prelude](index.md)

# Struct Query 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#78)

``` rust
pub struct Query<T>(pub T)
where
    T: QueryInput;
```

Request query string parameters parsed into `T`.

Mark `T` with `#[laravel::query]`. `Query<T>` reads only the query string (ignoring the body) and doesn’t consume the request body, so it may appear in any position in a handler’s arguments, including before [`Valid`](struct.Valid.md "struct laravel::prelude::Valid") or [`Request`](../http/struct.Request.md "struct laravel::http::Request").

Fields with a fallback (`Option<T>`, `#[default]`, `#[default = expr]`, or `#[serde(default)]`) are lenient: missing, blank (`?q=`), or invalid (`?page=abc`) values fall back to `None` or their default. Fields without a fallback are required and fail with `400 Bad Request`.

``` rust
use laravel::prelude::*;

#[laravel::query]
pub struct Search {
    #[default]
    q: String,
    #[default = 1]
    page: u32,
}

pub async fn index(Query(search): Query<Search>) -> String {
    format!("Searching for '{}' on page {}", search.q, search.page)
}
```

<a id="fields"></a>

## Tuple Fields

<a id="structfield.0"></a>

[§](#structfield.0)`0: T`

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Query](../http/struct.Query.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [QueryInput](../http/trait.QueryInput.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

#### `fn clone(&self) -> Query<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Copy-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

### impl\<T\> [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) for [Query](../http/struct.Query.md)\<T\>

where T: [Copy](https://doc.rust-lang.org/nightly/core/marker/trait.Copy.html) + [QueryInput](../http/trait.QueryInput.md),

<a id="impl-Debug-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Query](../http/struct.Query.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) + [QueryInput](../http/trait.QueryInput.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

### impl\<T\> [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) for [Query](../http/struct.Query.md)\<T\>

where T: [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) + [QueryInput](../http/trait.QueryInput.md),

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

#### `fn default() -> Query<T>`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Deref-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#80)

### impl\<T\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Query](../http/struct.Query.md)\<T\>

where T: [QueryInput](../http/trait.QueryInput.md),

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#81)

#### `type Target = T`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#83)

#### `fn deref(&self) -> &<Query<T> as Deref>::Target`

Dereferences the value.

<a id="impl-DerefMut-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#88)

### impl\<T\> [DerefMut](https://doc.rust-lang.org/nightly/core/ops/deref/trait.DerefMut.html) for [Query](../http/struct.Query.md)\<T\>

where T: [QueryInput](../http/trait.QueryInput.md),

<a id="method.deref_mut"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#89)

#### `fn deref_mut(&mut self) -> &mut <Query<T> as Deref>::Target`

Mutably dereferences the value.

<a id="impl-Eq-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

### impl\<T\> [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) for [Query](../http/struct.Query.md)\<T\>

where T: [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [QueryInput](../http/trait.QueryInput.md),

<a id="impl-FromRequestParts%3CS%3E-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#94)

### impl\<S, T\> [FromRequestParts](https://docs.rs/axum-core/0.5.6/x86_64-unknown-linux-gnu/axum_core/extract/trait.FromRequestParts.html)\<S\> for [Query](../http/struct.Query.md)\<T\>

where S: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html), T: [DeserializeOwned](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/de/trait.DeserializeOwned.html) + [QueryInput](../http/trait.QueryInput.md) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

<a id="associatedtype.Rejection"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#99)

#### `type Rejection = Error`

If the extractor fails it’ll use this “rejection” type. A rejection is a kind of error that can be converted into a response.

<a id="method.from_request_parts"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#101)

#### `async fn from_request_parts( parts: &mut Parts, _state: &S, ) -> Result<Query<T>, Error>`

Perform the extraction.

<a id="impl-Hash-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

### impl\<T\> [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html) for [Query](../http/struct.Query.md)\<T\>

where T: [Hash](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html) + [QueryInput](../http/trait.QueryInput.md),

<a id="method.hash"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

#### `fn hash<__H>(&self, state: &mut __H)`

where \_\_H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html),

Feeds this value into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#tymethod.hash)

<a id="method.hash_slice"></a>

1.3.0 · [Source](https://doc.rust-lang.org/nightly/src/core/hash/mod.rs.html#234-236)

#### `fn hash_slice<H>(data: &[Self], state: &mut H)`

where H: [Hasher](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html), Self: [Sized](https://doc.rust-lang.org/nightly/core/marker/trait.Sized.html),

Feeds a slice of this type into the given [`Hasher`](https://doc.rust-lang.org/nightly/core/hash/trait.Hasher.html "trait core::hash::Hasher"). [Read more](https://doc.rust-lang.org/nightly/core/hash/trait.Hash.html#method.hash_slice)

<a id="impl-PartialEq-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

### impl\<T\> [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) for [Query](../http/struct.Query.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) + [QueryInput](../http/trait.QueryInput.md),

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

#### `fn eq(&self, other: &Query<T>) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-Query%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/validation/query.rs#77)

### impl\<T\> [StructuralPartialEq](https://doc.rust-lang.org/nightly/core/marker/trait.StructuralPartialEq.html) for [Query](../http/struct.Query.md)\<T\>

where T: [PartialEq](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html) + [QueryInput](../http/trait.QueryInput.md),
