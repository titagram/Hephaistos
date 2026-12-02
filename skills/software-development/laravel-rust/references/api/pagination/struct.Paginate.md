> Laravel Rust 0.1.4 · `laravel::pagination::Paginate` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/pagination/struct.Paginate.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#679)

[laravel](../index.md)::[pagination](index.md)

# Struct Paginate 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#679)

``` rust
pub struct Paginate<P> { /* private fields */ }
```

A page of a query, which the query fetches when you `.await` it. [`paginate`](../db/struct.Builder.md#method.paginate "method laravel::db::Builder::paginate"), [`simple_paginate`](../db/struct.Builder.md#method.simple_paginate "method laravel::db::Builder::simple_paginate"), and [`cursor_paginate`](../db/struct.Builder.md#method.cursor_paginate "method laravel::db::Builder::cursor_paginate") return one.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Paginate%3CCursorPaginator%3CT%3E%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#360)

### impl\<T\> [Paginate](struct.Paginate.md)\<[CursorPaginator](struct.CursorPaginator.md)\<T\>\>

<a id="method.cursor"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#366)

#### `pub fn cursor(self, cursor: impl IntoCursor) -> Paginate<CursorPaginator<T>>`

Fetch the page after or before `cursor`, such as a cursor from a JSON body, instead of the page that the request’s cursor names.

Passing `None` reads the request’s cursor. If the text isn’t a cursor of the query’s ordering, the query fetches the first page.

<a id="method.cursor_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#373)

#### `pub fn cursor_name( self, name: impl Into<String>, ) -> Paginate<CursorPaginator<T>>`

Read the cursor from the query parameter `name` instead of `cursor`, and write it to that parameter in the page URLs. With different names, one page may show two paginated lists.

<a id="impl-Paginate%3CPaginator%3CT%3E%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#702)

### impl\<T\> [Paginate](struct.Paginate.md)\<[Paginator](struct.Paginator.md)\<T\>\>

<a id="method.page"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#705)

#### `pub fn page(self, page: impl Into<Option<u64>>) -> Paginate<Paginator<T>>`

Fetch page `page`, such as a page number from a JSON body, instead of the page that the request asks for. Passing `None` fetches the page that the request asks for.

<a id="method.page_name"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#713)

#### `pub fn page_name(self, name: impl Into<String>) -> Paginate<Paginator<T>>`

Read the page number from the query parameter `name` instead of `page`, and write it to that parameter in the page URLs. With different names, one page may show two paginated lists.

<a id="impl-Paginate%3CSimplePaginator%3CT%3E%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#720)

### impl\<T\> [Paginate](struct.Paginate.md)\<[SimplePaginator](struct.SimplePaginator.md)\<T\>\>

<a id="method.page-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#723)

#### `pub fn page(self, page: impl Into<Option<u64>>) -> Paginate<SimplePaginator<T>>`

Fetch page `page`, such as a page number from a JSON body, instead of the page that the request asks for. Passing `None` fetches the page that the request asks for.

<a id="method.page_name-1"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#731)

#### `pub fn page_name(self, name: impl Into<String>) -> Paginate<SimplePaginator<T>>`

Read the page number from the query parameter `name` instead of `page`, and write it to that parameter in the page URLs. With different names, one page may show two paginated lists.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Paginate%3CP%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#691)

### impl\<P\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Paginate](struct.Paginate.md)\<P\>

Available on **crate feature `database`** only.

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#692)

#### `fn fmt(&self, formatter: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-IntoFuture-for-Paginate%3CP%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#738)

### impl\<P\> [IntoFuture](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html) for [Paginate](struct.Paginate.md)\<P\>

where P: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Available on **crate feature `database`** only.

<a id="associatedtype.Output"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#739)

#### `type Output = Result<P, Error>`

The output that the future will produce on completion.

<a id="associatedtype.IntoFuture"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#740)

#### `type IntoFuture = Pin<Box<dyn Future<Output = Result<P, Error>> + Send>>`

Which kind of future are we turning this into?

<a id="method.into_future"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#742)

#### `fn into_future(self) -> <Paginate<P> as IntoFuture>::IntoFuture`

Creates a future from a value. [Read more](https://doc.rust-lang.org/nightly/core/future/into_future/trait.IntoFuture.html#tymethod.into_future)
