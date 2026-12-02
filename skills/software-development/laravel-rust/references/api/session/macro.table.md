> Laravel Rust 0.1.4 · `laravel::session::table` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/session/macro.table.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#73)

[laravel](../index.md)::[session](index.md)

# Macro table 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#73)

``` rust
table!() { /* proc-macro */ }
```

Define a migration’s `migrate` function to create the `database` session driver’s table.

Put the macro alone in a migration file, and it creates the `sessions` table. To change the table, replace the macro with the migration the [session guide](../../manual/session.md#the-database-session-table) shows, then edit it.

``` rust
// database/migrations/0001_01_01_000000_create_sessions_table.rs
laravel::session::table!();
```
