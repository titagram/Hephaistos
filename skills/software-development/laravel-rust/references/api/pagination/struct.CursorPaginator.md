> Laravel Rust 0.1.4 · `laravel::pagination::CursorPaginator` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/pagination/struct.CursorPaginator.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#34)

[laravel](../index.md)::[pagination](index.md)

# Struct CursorPaginator 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#34)

``` rust
pub struct CursorPaginator<T> { /* private fields */ }
```

A page of items that starts after the last item of the previous page, or before the first item of the next page. A query’s [`cursor_paginate`](../db/struct.Builder.md#method.cursor_paginate "method laravel::db::Builder::cursor_paginate") returns one.

A cursor is URL-safe base64 text that holds the values of one row’s ordered columns. If the request has no cursor, or its text isn’t a cursor of the query’s ordering, the query fetches the first page.

A `CursorPaginator` serializes with its items under `data`, along with `path`, `per_page`, `next_cursor`, `next_page_url`, `prev_cursor`, and `prev_page_url`.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-CursorPaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#48)

### impl\<T\> [CursorPaginator](struct.CursorPaginator.md)\<T\>

<a id="method.items"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#50)

#### `pub fn items(&self) -> &[T]`

Return the items on this page.

<a id="method.into_items"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#55)

#### `pub fn into_items(self) -> Vec<T>`

Return the items on this page by value.

<a id="method.map"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#61)

#### `pub fn map<U>(self, map: impl FnMut(T) -> U) -> CursorPaginator<U>`

Replace each item with the value that `map` returns for it, such as a response struct for a model.

<a id="method.per_page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#74)

#### `pub const fn per_page(&self) -> u64`

Return the number of items that a page holds.

<a id="method.on_first_page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#79)

#### `pub fn on_first_page(&self) -> bool`

Return whether this is the first page.

<a id="method.has_more_pages"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#87)

#### `pub fn has_more_pages(&self) -> bool`

Return whether another page follows this one.

<a id="method.previous_cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#95)

#### `pub fn previous_cursor(&self) -> Option<String>`

Return the cursor of the previous page, or `None` on the first page.

<a id="method.next_cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#101)

#### `pub fn next_cursor(&self) -> Option<String>`

Return the cursor of the next page, or `None` on the last page.

<a id="method.cursor_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#107)

#### `pub fn cursor_name(&self) -> &str`

Return the query parameter name used in generated page URLs, such as `"cursor"`.

<a id="method.previous_page_url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#112)

#### `pub fn previous_page_url(&self) -> Option<String>`

Return the URL of the previous page, or `None` on the first page.

<a id="method.next_page_url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#117)

#### `pub fn next_page_url(&self) -> Option<String>`

Return the URL of the next page, or `None` on the last page.

<a id="method.with_query_string"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#123)

#### `pub fn with_query_string(self) -> CursorPaginator<T>`

Keep the current request’s query parameters, such as filters, in the page URLs.

<a id="method.appends"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#136)

#### `pub fn appends(self, query: impl Serialize) -> CursorPaginator<T>`

Add query parameters to the page URLs. Pass key-value pairs, such as `[("view", "grid")]`, or a struct, such as the request’s filters. A `None` value adds no parameter.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `query` isn’t a list of pairs or a struct of single values. For example, a field that holds a struct or a list panics.

<a id="method.with_path"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#143)

#### `pub fn with_path(self, path: impl Into<String>) -> CursorPaginator<T>`

Build the page URLs from `path`, such as `/admin/users`, instead of from the request’s URL.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-CursorPaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#33)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [CursorPaginator](struct.CursorPaginator.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#33)

#### `fn clone(&self) -> CursorPaginator<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-CursorPaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#33)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [CursorPaginator](struct.CursorPaginator.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#33)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Paginated-for-CursorPaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#175)

### impl\<T\> [Paginated](../head/trait.Paginated.md) for [CursorPaginator](struct.CursorPaginator.md)\<T\>

<a id="method.page_param"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#176)

#### `fn page_param(&self) -> &str`

The query parameter name used for pagination, such as `"page"` or `"cursor"`.

<a id="method.previous_page_url-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#180)

#### `fn previous_page_url(&self) -> Option<String>`

The URL of the previous page, or `None` on the first page.

<a id="method.next_page_url-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#184)

#### `fn next_page_url(&self) -> Option<String>`

The URL of the next page, or `None` on the last page.

<a id="impl-ProvidesScrollMetadata-for-CursorPaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#190)

### impl\<T\> [ProvidesScrollMetadata](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/trait.ProvidesScrollMetadata.html) for [CursorPaginator](struct.CursorPaginator.md)\<T\>

Available on **crate feature `inertia`** only.

<a id="method.scroll_metadata"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#191)

#### `fn scroll_metadata(&self) -> ScrollMetadata`

Get the pagination metadata.

<a id="impl-Serialize-for-CursorPaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#149)

### impl\<T\> [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) for [CursorPaginator](struct.CursorPaginator.md)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#150)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
