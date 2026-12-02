> Laravel Rust 0.1.4 · `laravel::db::manager` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/db/fn.manager.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#786)

[laravel](../index.md)::[db](index.md)

# Function manager 

[Source](https://docs.rs/crate/laravel-rust-database/0.1.4/source/src/db.rs#786)

``` rust
pub fn manager() -> Inject<DatabaseManager>
```

Return the current application’s [`DatabaseManager`](struct.DatabaseManager.md "struct laravel::db::DatabaseManager").

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context, or when the application has no database manager.
