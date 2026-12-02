> Laravel Rust 0.1.4 · `laravel::console::Command` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/trait.Command.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#168)

[laravel](../index.md)::[console](index.md)

# Trait Command 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#168)

``` rust
pub trait Command:
    Parser
    + Send
    + 'static {
    const LONG_RUNNING: bool = false;
    const TICKS: bool = false;

    // Required method
    fn handle(
        self,
        console: &mut Console,
    ) -> impl Future<Output = Result<u8, Error>> + Send;
}
```

A command that parses its arguments with clap.

Most commands implement this trait with [`command`](attr.command.md "attr laravel::console::command"). The command’s clap definition supplies its name, description, arguments, and options. Each run boots the application and gets a fresh application context.

<a id="provided-associated-consts"></a>

## Provided Associated Constants

<a id="associatedconstant.LONG_RUNNING"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#173)

#### `const LONG_RUNNING: bool = false`

Whether the command runs until something stops it, as a server or a worker does.

A long-running command has no `command` span, so no span stays open for the life of the process. [`command`](attr.command.md "attr laravel::console::command") sets this constant from its `long_running` option.

<a id="associatedconstant.TICKS"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#179)

#### `const TICKS: bool = false`

Whether the command runs the application’s [ticks](../task/struct.Ticks.md "struct laravel::task::Ticks") while it runs.

Tests that run the command don’t run its ticks. [`command`](attr.command.md "attr laravel::console::command") sets this constant from its `with_ticks` option.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.handle"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#187)

#### `fn handle( self, console: &mut Console, ) -> impl Future<Output = Result<u8, Error>> + Send`

Run the command and return its exit status.

<a id="errors"></a>

##### [§](#errors)Errors

An error fails the command. The console prints the error to stderr, Laravel reports it through the application’s error handler, and the command exits with status `1`.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>
