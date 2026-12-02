> Laravel Rust 0.1.4 · `laravel::embed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/macro.embed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#117)

[laravel](index.md)

# Macro embed 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#117)

``` rust
embed!() { /* proc-macro */ }
```

Embed a directory’s files in the binary as an [`Embedded`](embed/struct.Embedded.md "struct laravel::embed::Embedded").

The path is relative to the crate’s `Cargo.toml`, as in `laravel::embed!("resources/views")`.
