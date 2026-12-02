> Laravel Rust 0.1.4 · `laravel::workflow::tables` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/workflow/macro.tables.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#83)

[laravel](../index.md)::[workflow](index.md)

# Macro tables 

[Source](https://docs.rs/crate/laravel-rust-database-macros/0.1.4/source/src/lib.rs#83)

``` rust
tables!() { /* proc-macro */ }
```

Define a migration’s `migrate` function to create the `database` workflow store’s tables.

Put the macro alone in a migration file, and it creates the `workflow_runs`, `workflow_steps`, `workflow_waits`, `workflow_resumes`, and `workflow_attributes` tables. To change the tables, replace the macro with the migration the [workflows guide](../../manual/workflows.md#the-workflow-tables) shows, then edit it.

``` rust
// database/migrations/0001_01_01_000003_create_workflow_tables.rs
laravel::workflow::tables!();
```
