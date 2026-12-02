> Laravel Rust 0.1.4 · `laravel::pagination::current_page` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/pagination/fn.current_page.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#77)

[laravel](../index.md)::[pagination](index.md)

# Function current_page 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/pagination/mod.rs#77)

``` rust
pub fn current_page() -> u64
```

Return the page that the current request asks for in its `page` query parameter, for building a [`Paginator`](struct.Paginator.md "struct laravel::pagination::Paginator") yourself.

`current_page` reads the parameter the same way [`paginate`](../db/struct.Builder.md#method.paginate "method laravel::db::Builder::paginate") does. If the parameter is missing, or isn’t a whole number of at least 1, the page is 1. Pages stop at `u32::MAX`, so an offset such as `(page - 1) * 15` can’t overflow.

``` rust
assert_eq!(laravel::pagination::current_page(), 1);
```
