> Laravel Rust 0.1.4 · `laravel::console::commands` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/fn.commands.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#209)

[laravel](../index.md)::[console](index.md)

# Function commands 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#209)

``` rust
pub fn commands() -> Command
```

The current application’s console definition, with every registered command.

Returns a copy that includes the global options and help, so changing it doesn’t change the registered commands. During a command, the definition’s binary name is the name the command was run with. In HTTP handlers and application scopes, the binary name is `app`.

``` rust
let definition = laravel::console::commands();
assert!(definition.find_subcommand("route:list").is_some());
```

<a id="panics"></a>

## [§](#panics)Panics

Panics outside a request, a command, or \[`Application::scope`\].
