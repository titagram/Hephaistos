> Laravel Rust 0.1.4 · `laravel::search::Document` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/search/derive.Document.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#79)

[laravel](../index.md)::[search](index.md)

# Derive Macro Document 

[Source](https://docs.rs/crate/laravel-rust-model-macros/0.1.4/source/src/lib.rs#79)

``` rust
#[derive(Document)]
{
    // Attributes available to this derive:
    #[search]
}
```

Derive a search document’s fields from its `#[search(..)]` marks, for `#[model(searchable(document = PostDocument))]`.
