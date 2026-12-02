> Laravel Rust 0.1.4 · `laravel::console::CommandResult` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/trait.CommandResult.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#261)

[laravel](../index.md)::[console](index.md)

# Trait CommandResult 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#261)

``` rust
pub trait CommandResult: Result { }
```

What a command function or a command struct’s `handle` method may return.

`()` and `Ok(())` exit with status `0`, and a `u8` exits with that status. The error type must be [`laravel::Error`](../struct.Error.md "struct laravel::Error"), which `?` converts other errors into, so a command that returns another `Result` doesn’t compile:

[ⓘ](trait.CommandResult.md)

``` rust
use laravel::console::clap;
#[derive(clap::Parser)]
struct Invalid;
#[laravel::console::command]
impl Invalid {
    async fn handle(self) -> std::io::Result<()> { Ok(()) }
}
```

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait **is** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="foreign-impls"></a>

## Implementations on Foreign Types

<a id="impl-CommandResult-for-()"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#267)

### `impl CommandResult for ()`

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#279)

### `impl CommandResult for Result<(), Error>`

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#285)

### `impl CommandResult for Result<u8, Error>`

<a id="impl-CommandResult-for-u8"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#273)

### `impl CommandResult for u8`

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
