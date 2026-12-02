> Laravel Rust 0.1.4 · `laravel::pagination::Paginator` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/pagination/struct.Paginator.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#42)

[laravel](../index.md)::[pagination](index.md)

# Struct Paginator 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#42)

``` rust
pub struct Paginator<T> { /* private fields */ }
```

A page of items, with the total number of items and a link to every page. A query’s [`paginate`](../db/struct.Builder.md#method.paginate "method laravel::db::Builder::paginate") counts the matching rows and then fetches one page.

A `Paginator` serializes with its items under `data`, along with `current_page`, `last_page`, `per_page`, `total`, `from`, `to`, `path`, `first_page_url`, `last_page_url`, `prev_page_url`, `next_page_url`, and `links`.

`from` and `to` are the 1-based positions of the page’s first and last items, or `null` on an empty page. `links` is a list of `{ url, label, page, active }` entries to render. The list holds the previous page, the pages around the current page, the first two and last two pages, and the next page. A `...` entry with a `null` URL stands for the pages that the list leaves out.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Paginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#218)

### impl\<T\> [Paginator](struct.Paginator.md)\<T\>

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#232)

#### `pub fn new( items: Vec<T>, total: u64, per_page: u64, current_page: u64, ) -> Paginator<T>`

Create a paginator for one page of items, out of `total` items.

The page URLs start from the current request’s URL, or from the application’s URL outside a request. Page numbers run from 1 to `u32::MAX`, and a page holds at least 1 item.

``` rust
use laravel::pagination::Paginator;

let page = Paginator::new(vec!["Taylor", "Abigail"], 12, 2, 3);

assert_eq!(page.last_page(), 6);
assert!(page.has_more_pages());
```

<a id="method.items"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#247)

#### `pub fn items(&self) -> &[T]`

Return the items on this page.

<a id="method.into_items"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#252)

#### `pub fn into_items(self) -> Vec<T>`

Return the items on this page by value.

<a id="method.map"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#258)

#### `pub fn map<U>(self, map: impl FnMut(T) -> U) -> Paginator<U>`

Replace each item with the value that `map` returns for it, such as a response struct for a model.

<a id="method.current_page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#268)

#### `pub const fn current_page(&self) -> u64`

Return the page number, starting at 1.

<a id="method.last_page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#273)

#### `pub fn last_page(&self) -> u64`

Return the number of the last page. When there are no items, the last page is 1.

<a id="method.per_page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#278)

#### `pub const fn per_page(&self) -> u64`

Return the number of items that a page holds.

<a id="method.total"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#283)

#### `pub const fn total(&self) -> u64`

Return the number of items across all pages.

<a id="method.has_more_pages"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#288)

#### `pub fn has_more_pages(&self) -> bool`

Return whether another page follows this one.

<a id="method.url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#293)

#### `pub fn url(&self, page: u64) -> String`

Return the URL of page `page`.

<a id="method.page_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#298)

#### `pub fn page_name(&self) -> &str`

Return the query parameter name used in generated page URLs, such as `"page"`.

<a id="method.previous_page_url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#303)

#### `pub fn previous_page_url(&self) -> Option<String>`

Return the URL of the previous page, or `None` on the first page.

<a id="method.next_page_url"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#308)

#### `pub fn next_page_url(&self) -> Option<String>`

Return the URL of the next page, or `None` on the last page.

<a id="method.with_query_string"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#314)

#### `pub fn with_query_string(self) -> Paginator<T>`

Keep the current request’s query parameters, such as filters and sorting, in the page URLs.

<a id="method.appends"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#336)

#### `pub fn appends(self, query: impl Serialize) -> Paginator<T>`

Add query parameters to the page URLs. Pass key-value pairs, such as `[("view", "grid")]`, or a struct, such as the request’s filters. A `None` value adds no parameter.

``` rust
use laravel::pagination::Paginator;

let page = Paginator::new(vec!["Taylor"], 30, 15, 1)
    .appends([("view", Some("grid")), ("sort", None)]);

assert_eq!(page.next_page_url().unwrap(), "/?view=grid&page=2");
```

<a id="panics"></a>

##### [§](#panics)Panics

Panics when `query` isn’t a list of pairs or a struct of single values. For example, a field that holds a struct or a list panics.

<a id="method.with_path"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#343)

#### `pub fn with_path(self, path: impl Into<String>) -> Paginator<T>`

Build the page URLs from `path`, such as `/admin/users`, instead of from the request’s URL.

<a id="method.on_each_side"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#350)

#### `pub const fn on_each_side(self, count: u64) -> Paginator<T>`

Set how many pages on each side of the current page `links` includes. The default is 3.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Paginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#41)

### impl\<T\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Paginator](struct.Paginator.md)\<T\>

where T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html),

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#41)

#### `fn clone(&self) -> Paginator<T>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Paginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#41)

### impl\<T\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Paginator](struct.Paginator.md)\<T\>

where T: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#41)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Paginated-for-Paginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#624)

### impl\<T\> [Paginated](../head/trait.Paginated.md) for [Paginator](struct.Paginator.md)\<T\>

<a id="method.page_param"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#625)

#### `fn page_param(&self) -> &str`

The query parameter name used for pagination, such as `"page"` or `"cursor"`.

<a id="method.previous_page_url-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#629)

#### `fn previous_page_url(&self) -> Option<String>`

The URL of the previous page, or `None` on the first page.

<a id="method.next_page_url-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#633)

#### `fn next_page_url(&self) -> Option<String>`

The URL of the next page, or `None` on the last page.

<a id="impl-ProvidesScrollMetadata-for-Paginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#653)

### impl\<T\> [ProvidesScrollMetadata](https://docs.rs/laravel-rust/0.1.4/laravel/inertia/trait.ProvidesScrollMetadata.html) for [Paginator](struct.Paginator.md)\<T\>

Available on **crate feature `inertia`** only.

<a id="method.scroll_metadata"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#654)

#### `fn scroll_metadata(&self) -> ScrollMetadata`

Get the pagination metadata.

<a id="impl-Serialize-for-Paginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#552)

### impl\<T\> [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html) for [Paginator](struct.Paginator.md)\<T\>

where T: [Serialize](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html),

<a id="method.serialize"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#553)

#### `fn serialize<S>( &self, serializer: S, ) -> Result<<S as Serializer>::Ok, <S as Serializer>::Error>`

where S: [Serializer](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serializer.html),

Serialize this value into the given Serde serializer. [Read more](https://docs.rs/serde_core/1.0.229/x86_64-unknown-linux-gnu/serde_core/ser/trait.Serialize.html#tymethod.serialize)
