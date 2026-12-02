> Laravel Rust 0.1.4 · `laravel::config::workflow` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/workflow/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#38)

[laravel](../../index.md)::[config](../index.md)

# Module workflow 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#38)

The `workflow` configuration section, which holds the named stores that keep workflow runs.

<a id="structs"></a>

## Structs

[CustomStore](struct.CustomStore.md)  
A store that uses a driver the application or a package registers by name.

[DatabaseStore](struct.DatabaseStore.md)  
A store that keeps runs in the `workflow_runs`, `workflow_steps`, `workflow_waits`, `workflow_resumes`, and `workflow_attributes` tables, with the `database` driver.

[Workflow](struct.Workflow.md)  
The named workflow stores, each using a built-in or registered driver.

<a id="enums"></a>

## Enums

[StoreConfig](enum.StoreConfig.md)  
Where a named store keeps workflow runs.
