> Laravel Rust 0.1.4 · `laravel::head::Paginated` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/head/trait.Paginated.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/mod.rs#12)

[laravel](../index.md)::[head](index.md)

# Trait Paginated 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/mod.rs#12)

``` rust
pub trait Paginated {
    // Required methods
    fn page_param(&self) -> &str;
    fn previous_page_url(&self) -> Option<String>;
    fn next_page_url(&self) -> Option<String>;
}
```

A paginated collection that supplies canonical, previous, and next page links to `Head::paginated`.

Laravel implements this trait for `Paginator`, `SimplePaginator`, and `CursorPaginator`.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.page_param"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/mod.rs#14)

#### `fn page_param(&self) -> &str`

The query parameter name used for pagination, such as `"page"` or `"cursor"`.

<a id="tymethod.previous_page_url"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/mod.rs#17)

#### `fn previous_page_url(&self) -> Option<String>`

The URL of the previous page, or `None` on the first page.

<a id="tymethod.next_page_url"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/http/mod.rs#20)

#### `fn next_page_url(&self) -> Option<String>`

The URL of the next page, or `None` on the last page.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-Paginated-for-CursorPaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/cursor.rs#175)

### impl\<T\> [Paginated](trait.Paginated.md) for [CursorPaginator](../pagination/struct.CursorPaginator.md)\<T\>

<a id="impl-Paginated-for-Paginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#624)

### impl\<T\> [Paginated](trait.Paginated.md) for [Paginator](../pagination/struct.Paginator.md)\<T\>

<a id="impl-Paginated-for-SimplePaginator%3CT%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#638)

### impl\<T\> [Paginated](trait.Paginated.md) for [SimplePaginator](../pagination/struct.SimplePaginator.md)\<T\>
