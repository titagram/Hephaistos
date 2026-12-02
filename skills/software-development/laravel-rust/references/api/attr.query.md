> Laravel Rust 0.1.4 · `laravel::query` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/attr.query.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#53)

[laravel](index.md)

# Attribute Macro query 

[Source](https://docs.rs/crate/laravel-rust-http-macros/0.1.4/source/src/lib.rs#53)

``` rust
#[query]
```

Declare a struct that a request’s query string fills.

The struct derives `Deserialize`, [`Validate`](validation/trait.Validate.md "trait laravel::validation::Validate"), and [`QueryInput`](http/trait.QueryInput.md "trait laravel::http::QueryInput"), so handlers may extract it with [`Query<T>`](http/struct.Query.md "struct laravel::http::Query") or read it with [`Request::query`](http/struct.Request.md#method.query "method laravel::http::Request::query").

Fields with a fallback (`Option<T>`, [`Sometimes<T>`](validation/enum.Sometimes.md "enum laravel::validation::Sometimes"), `#[default]`, `#[default = expr]`, or `#[serde(default)]`) are lenient: missing, blank (`?q=`), wrong-type (`?page=abc`), or rule-failing (`?page=0`) values fall back to `None`, `Missing`, or their default. Fields without a fallback are required and fail with `400 Bad Request` when missing or invalid.

``` rust
use laravel::prelude::*;

#[laravel::query]
pub struct Search {
    #[default]
    pub q: String,
    #[default = 1]
    #[validate(min_value(1))]
    pub page: u32,
    pub tag: Option<String>,
}

async fn index(Query(search): Query<Search>) -> String {
    format!("{} (page {})", search.q, search.page)
}
```
