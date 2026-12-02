> Laravel Rust 0.1.4 · `laravel::pagination::SimplePaginator` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/pagination/struct.SimplePaginator.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#57)

[laravel](../index.md)::[pagination](index.md)

# Struct SimplePaginator 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#57)

``` rust
pub struct SimplePaginator<T> { /* private fields */ }
```

A page of items that knows only whether another page follows.

A query’s [`simple_paginate`](../db/struct.Builder.md#method.simple_paginate "method laravel::db::Builder::simple_paginate") fetches one row more than the page holds instead of counting every row, which suits large tables and “load more” lists.

A `SimplePaginator` serializes like a [`Paginator`](struct.Paginator.md "struct laravel::pagination::Paginator"), but without `last_page`, `total`, `last_page_url`, and `links`, and with `current_page_url`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SimplePaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#407)

### impl\<T\> [SimplePaginator](struct.SimplePaginator.md)\<T\>

<a id="method.items"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#419)

#### `pub fn items(&self) -> &[T]`

Return the items on this page.

<a id="method.into_items"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#424)

#### `pub fn into_items(self) -> Vec<T>`

Return the items on this page by value.

<a id="method.map"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#430)

#### `pub fn map<U>(self, map: impl FnMut(T) -> U) -> SimplePaginator<U>`

Replace each item with the value that `map` returns for it, such as a response struct for a model.

<a id="method.current_page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#439)

#### `pub const fn current_page(&self) -> u64`

Return the page number, starting at 1.

<a id="method.per_page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#444)

#### `pub const fn per_page(&self) -> u64`

Return the number of items that a page holds.

<a id="method.has_more_pages"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#449)

#### `pub const fn has_more_pages(&self) -> bool`

Return whether another page follows this one.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#454)

#### `pub fn url(&self, page: u64) -> String`

Return the URL of page `page`.

<a id="method.page_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#459)

#### `pub fn page_name(&self) -> &str`

Return the query parameter name used in generated page URLs, such as `"page"`.

<a id="method.previous_page_url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#464)

#### `pub fn previous_page_url(&self) -> Option<String>`

Return the URL of the previous page, or `None` on the first page.

<a id="method.next_page_url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#469)

#### `pub fn next_page_url(&self) -> Option<String>`

Return the URL of the next page, or `None` on the last page.

<a id="method.with_query_string"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#475)

#### `pub fn with_query_string(self) -> SimplePaginator<T>`

Keep the current request’s query parameters, such as filters and sorting, in the page URLs.

<a id="method.appends"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#488)

#### `pub fn appends(self, query: impl Serialize) -> SimplePaginator<T>`

Add query parameters to the page URLs. Pass key-value pairs, such as `[("view", "grid")]`, or a struct, such as the request’s filters. A `None` value adds no parameter.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `query` isn’t a list of pairs or a struct of single values. For example, a field that holds a struct or a list panics.

<a id="method.with_path"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#495)

#### `pub fn with_path(self, path: impl Into<String>) -> SimplePaginator<T>`

Build the page URLs from `path`, such as `/admin/users`, instead of from the request’s URL.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SimplePaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#56)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [SimplePaginator](struct.SimplePaginator.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#56)

#### `fn clone(&self) -> SimplePaginator<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SimplePaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#56)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [SimplePaginator](struct.SimplePaginator.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#56)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Paginated-for-SimplePaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#638)

### impl\<T\> [Paginated](../head/trait.Paginated.md) for [SimplePaginator](struct.SimplePaginator.md)\<T\>

<a id="method.page_param"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#639)

#### `fn page_param(&self) -> &str`

The query parameter name used for pagination, such as `"page"` or `"cursor"`.

<a id="method.previous_page_url-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#643)

#### `fn previous_page_url(&self) -> Option<String>`

The URL of the previous page, or `None` on the first page.

<a id="method.next_page_url-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#647)

#### `fn next_page_url(&self) -> Option<String>`

The URL of the next page, or `None` on the last page.

<a id="impl-ProvidesScrollMetadata-for-SimplePaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#660)

### impl\<T\> [ProvidesScrollMetadata](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/trait.ProvidesScrollMetadata.html) for [SimplePaginator](struct.SimplePaginator.md)\<T\>

Available on **crate feature `inertia`** only.

<a id="method.scroll_metadata"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#661)

#### `fn scroll_metadata(&self) -> ScrollMetadata`

Get the pagination metadata.

<a id="impl-Serialize-for-SimplePaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#591)

### impl\<T\> [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) for [SimplePaginator](struct.SimplePaginator.md)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#592)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
