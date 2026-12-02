> Laravel Rust 0.1.4 · `laravel::feature::table` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/feature/macro.table.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#78)

[laravel](../index.md)::[feature](index.md)

# Macro table 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#78)

``` rust
table!() { /* proc-macro */ }
```

Define a migration’s `migrate` function to create the `database` feature store’s table.

Put the macro alone in a migration file, and it creates the `features` table. To change the table, replace the macro with the migration the [feature flags guide](../../manual/feature-flags.md#the-features-table) shows, then edit it.

``` rust
// database/migrations/0001_01_01_000000_create_features_table.rs
laravel::feature::table!();
```
