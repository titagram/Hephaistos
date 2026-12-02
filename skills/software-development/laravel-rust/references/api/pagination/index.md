> Laravel Rust 0.1.4 · `laravel::pagination` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/pagination/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/pagination.rs#1)

[laravel](../index.md)

# Module pagination 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/pagination.rs#1)

Pages of query results, with the links that move between them.

A list of users or posts soon grows past what one response should hold. A query’s `paginate`, `simple_paginate`, or `cursor_paginate` method fetches one page and returns a [`Paginator`](struct.Paginator.md "struct laravel::pagination::Paginator"), [`SimplePaginator`](struct.SimplePaginator.md "struct laravel::pagination::SimplePaginator"), or [`CursorPaginator`](struct.CursorPaginator.md "struct laravel::pagination::CursorPaginator"). Each paginator knows the URLs of the pages around its own.

``` rust
use laravel::db;

let users = User::query().order_by(User::name).paginate(15).await?;

let emails = db::table("users")
    .select(["email"])
    .order_by("id")
    .simple_paginate::<String>(50)
    .await?;
```

A paginator reads its page number from the current request’s `page` query parameter, or its cursor from the `cursor` parameter. It serializes with its items under `data`, beside its page numbers and links. To learn how to render the links and paginate for Inertia, read the [pagination guide](../../manual/pagination.md).

<a id="structs"></a>

## Structs

[CursorPaginator](struct.CursorPaginator.md)  
A page of items that starts after the last item of the previous page, or before the first item of the next page. A query’s [`cursor_paginate`](../db/struct.Builder.md#method.cursor_paginate "method laravel::db::Builder::cursor_paginate") returns one.

[Paginate](struct.Paginate.md)  
A page of a query, which the query fetches when you `.await` it. [`paginate`](../db/struct.Builder.md#method.paginate "method laravel::db::Builder::paginate"), [`simple_paginate`](../db/struct.Builder.md#method.simple_paginate "method laravel::db::Builder::simple_paginate"), and [`cursor_paginate`](../db/struct.Builder.md#method.cursor_paginate "method laravel::db::Builder::cursor_paginate") return one.

[Paginator](struct.Paginator.md)  
A page of items, with the total number of items and a link to every page. A query’s [`paginate`](../db/struct.Builder.md#method.paginate "method laravel::db::Builder::paginate") counts the matching rows and then fetches one page.

[SimplePaginator](struct.SimplePaginator.md)  
A page of items that knows only whether another page follows.

<a id="traits"></a>

## Traits

[IntoCursor](trait.IntoCursor.md)  
Owned or borrowed cursor text that [`Paginate::cursor`](struct.Paginate.md#method.cursor "method laravel::pagination::Paginate::cursor") accepts.

<a id="functions"></a>

## Functions

[current_page](fn.current_page.md)  
Return the page that the current request asks for in its `page` query parameter, for building a [`Paginator`](struct.Paginator.md "struct laravel::pagination::Paginator") yourself.
