> Laravel Rust 0.1.4 · `laravel::console::Commands` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.Commands.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#313)

[laravel](../index.md)::[console](index.md)

# Struct Commands 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#313)

``` rust
pub struct Commands { /* private fields */ }
```

The commands that service providers and the application register.

Registration runs after the configuration is final and before services boot. Registering a command under a name that’s already taken replaces the earlier command.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Commands"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#325)

### `impl Commands`

<a id="method.add"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#344)

#### `pub fn add<C>(&mut self) -> &mut Commands`

where C: [Command](trait.Command.md),

Register a command by type, replacing any command with the same name.

``` rust
use laravel::console::{Commands, clap};

/// Display an inspiring quote.
#[derive(clap::Parser)]
#[command(name = "inspire")]
struct Inspire;

#[laravel::console::command]
impl Inspire {
    async fn handle(self) {}
}

let mut commands = Commands::default();
commands.add::<Inspire>();
```

<a id="method.discover"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#380)

#### `pub fn discover(&mut self, crate_name: &str) -> &mut Commands`

Register every command function that [`command`](attr.command.md "attr laravel::console::command") marks in a crate.

Discovery finds only command functions, so register command structs with [`add`](#method.add "method laravel::console::Commands::add"). Applications discover the `app` crate automatically, before their `with_commands` callbacks run, so the callbacks can still replace or add commands. A package discovers its own crate with [`Registrar::discover`](../container/struct.Registrar.md#method.discover).

Discovering a crate twice does nothing. If two command functions in one crate share a name, the application fails to start.

``` rust
use laravel::console::Commands;

let mut commands = Commands::default();
commands.discover(env!("CARGO_CRATE_NAME"));
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-CommandsInternals-for-Commands"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#480)

### `impl CommandsInternals for Commands`

<a id="method.definition"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#481)

#### `fn definition(&self) -> Command`

Build the root `clap::Command` definition for the application’s registered commands.

<a id="method.validate"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#507)

#### `fn validate(&self) -> Result<(), String>`

Validate all registered commands for conflicts and invalid clap definitions. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/console/trait.CommandsInternals.html#tymethod.validate)

<a id="method.run"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#537)

#### `async fn run( &self, program: OsString, arguments: Vec<OsString>, console: &mut Console, ) -> Result<u8, Error>`

Parse `arguments` and execute the matched command. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/console/trait.CommandsInternals.html#tymethod.run)

<a id="impl-Debug-for-Commands"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#319)

### `impl Debug for Commands`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#320)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-Commands"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#312)

### `impl Default for Commands`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/mod.rs#312)

#### `fn default() -> Commands`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)
