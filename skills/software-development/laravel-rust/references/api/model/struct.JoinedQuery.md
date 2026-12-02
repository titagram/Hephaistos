> Laravel Rust 0.1.4 · `laravel::model::JoinedQuery` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/struct.JoinedQuery.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#564)

[laravel](../index.md)::[model](index.md)

# Struct JoinedQuery 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#564)

``` rust
pub struct JoinedQuery<N, J>where
    N: Model,{ /* private fields */ }
```

One parent’s related models with their join rows, which [`ManyToMany::joined`](struct.ManyToMany.md#method.joined "method laravel::model::ManyToMany::joined") returns.

``` rust
let roles = user
    .roles()
    .joined()
    .query(|roles| {
        roles
            .filter(!Membership::expires_at.is_null())
            .order_by(Membership::created_at.desc())
    })
    .paginate(15)
    .await?;
```

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#584)

### impl\<N, J\> [JoinedQuery](struct.JoinedQuery.md)\<N, J\>

where N: [Model](trait.Model.md), J: [JoinRow](trait.JoinRow.md),

<a id="method.query"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#594)

#### `pub fn query( self, clauses: impl FnOnce(Builder<N>) -> Builder<N>, ) -> JoinedQuery<N, J>`

Adds clauses to the query of the related models, such as filters, an ordering, a limit, and relations to load into the models.

<a id="method.get"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#606)

#### `pub fn get( &self, ) -> impl Future<Output = Result<Vec<Joined<N, J>>, Error>> + Send + use<N, J>`

Runs the query and returns every related model with its join row.

<a id="errors"></a>

##### [§](#errors)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.first"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#620)

#### `pub fn first( &self, ) -> impl Future<Output = Result<Option<Joined<N, J>>, Error>> + Send + use<N, J>`

Returns the first related model with its join row, or `None` when the query matches none.

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.first_or_fail"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#639)

#### `pub fn first_or_fail( &self, ) -> impl Future<Output = Result<Joined<N, J>, Error>> + Send + use<N, J>`

Returns the first related model with its join row, or an error when the query matches none.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Returns [`ModelNotFound`](struct.ModelNotFound.md "struct laravel::model::ModelNotFound"), which responds with a `404`, when the parent is linked to no model that the query matches. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.find"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#673)

#### `pub fn find<K>( &self, key: K, ) -> impl Future<Output = Result<Option<Joined<N, J>>, Error>> + Send + use<N, J, K>`

where K: [ComparableTo](trait.ComparableTo.md)\<\<N as [Model](trait.Model.md)\>::[Key](trait.Model.md#associatedtype.Key)\>,

Returns the related model whose key is `key`, with its join row, or `None` when the parent isn’t linked to that model.

``` rust
let expires_at = user
    .roles()
    .joined()
    .find(role.id)
    .await?
    .and_then(|role| role.join.expires_at);
```

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.find_or_fail"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#689)

#### `pub fn find_or_fail<K>( &self, key: K, ) -> impl Future<Output = Result<Joined<N, J>, Error>> + Send + use<N, J, K>`

where K: [ComparableTo](trait.ComparableTo.md)\<\<N as [Model](trait.Model.md)\>::[Key](trait.Model.md#associatedtype.Key)\>,

Returns the related model whose key is `key`, with its join row, or an error when the parent isn’t linked to that model.

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns [`ModelNotFound`](struct.ModelNotFound.md "struct laravel::model::ModelNotFound"), which responds with a `404`, when the parent isn’t linked to the model. It also returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#707)

#### `pub fn paginate(&self, per_page: u64) -> Paginate<Paginator<Joined<N, J>>>`

Counts the related models, then fetches the requested page of `per_page` of them with their join rows, like [`Builder::paginate`](../db/struct.Builder.md#method.paginate "method laravel::db::Builder::paginate").

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.simple_paginate"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#720)

#### `pub fn simple_paginate( &self, per_page: u64, ) -> Paginate<SimplePaginator<Joined<N, J>>>`

Fetches the requested page of `per_page` related models with their join rows, without counting them, like [`Builder::simple_paginate`](../db/struct.Builder.md#method.simple_paginate "method laravel::db::Builder::simple_paginate").

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Returns an error when the connection can’t be resolved, the query fails, or a row can’t be read into the model.

<a id="method.cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#732)

#### `pub fn cursor( &self, ) -> Pin<Box<dyn Stream<Item = Result<Joined<N, J>, Error>> + Send>>`

Streams the related models with their join rows from one query, without loading them all into memory.

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Returns an error when the query loads relations, like [`Builder::cursor`](../db/struct.Builder.md#method.cursor "method laravel::db::Builder::cursor").

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#569)

### impl\<N, J\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [JoinedQuery](struct.JoinedQuery.md)\<N, J\>

where N: [Model](trait.Model.md),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#570)

#### `fn clone(&self) -> JoinedQuery<N, J>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#578)

### impl\<N, J\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [JoinedQuery](struct.JoinedQuery.md)\<N, J\>

where N: [Model](trait.Model.md),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/model/join_row.rs#579)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
