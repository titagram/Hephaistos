> Laravel Rust 0.1.4 · `laravel::cache::tables` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/cache/macro.tables.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#63)

[laravel](../index.md)::[cache](index.md)

# Macro tables 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#63)

``` rust
tables!() { /* proc-macro */ }
```

Define a migration’s `migrate` function to create the `database` cache store’s tables.

Put the macro alone in a migration file, and it creates the `cache` and `cache_locks` tables. To change the tables, replace the macro with the migration the [cache guide](../../manual/cache.md#the-database-store) shows, then edit it.

``` rust
// database/migrations/0001_01_01_000001_create_cache_table.rs
laravel::cache::tables!();
```
