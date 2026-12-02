> Laravel Rust 0.1.4 · `laravel::queue::tables` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/macro.tables.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#68)

[laravel](../index.md)::[queue](index.md)

# Macro tables 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#68)

``` rust
tables!() { /* proc-macro */ }
```

Define a migration’s `migrate` function to create the `database` queue driver’s tables.

Put the macro alone in a migration file, and it creates the `jobs`, `failed_jobs`, `job_batches`, and `job_batch_jobs` tables. To change the tables, replace the macro with the migration the [queues guide](../../manual/queues.md#the-jobs-table) shows, then edit it.

``` rust
// database/migrations/0001_01_01_000002_create_jobs_table.rs
laravel::queue::tables!();
```
