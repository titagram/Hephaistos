> Laravel Rust 0.1.4 · `laravel::model::join_row` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/model/attr.join_row.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#64)

[laravel](../index.md)::[model](index.md)

# Attribute Macro join_row 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#64)

``` rust
#[join_row]
```

Makes a struct of a join table’s columns a [`JoinRow`](trait.JoinRow.md "trait laravel::model::JoinRow").

Like [`#[model]`](attr.model.md "attr laravel::model::model"), the attribute derives `Clone`, `Debug`, and serde’s `Serialize`.
