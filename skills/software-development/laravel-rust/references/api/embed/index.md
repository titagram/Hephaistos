> Laravel Rust 0.1.4 · `laravel::embed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/embed/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/embed.rs#1)

[laravel](../index.md)

# Module embed 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/embed.rs#1)

Files compiled into the binary with [`embed!`](../macro.embed.md "macro laravel::embed"), such as a package’s views and assets.

A Rust binary is deployed without the sources of its dependencies, so packages embed the files they need at runtime, and a deployed application still has them.

<a id="structs"></a>

## Structs

[Embedded](struct.Embedded.md)  
A directory’s files, embedded in the binary with [`embed!`](../macro.embed.md), as in `laravel::embed!("resources/views")`.
