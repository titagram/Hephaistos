> Laravel Rust 0.1.4 · `laravel::console::command` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/attr.command.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#27)

[laravel](../index.md)::[console](index.md)

# Attribute Macro command 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#27)

``` rust
#[command]
```

Turn an async function into a command, or implement [`Command`](trait.Command.md "trait laravel::console::Command") from a command struct’s async `handle` method.

On a function, the attribute takes the command’s name, followed by any of clap’s `#[command(..)]` options, such as `visible_alias = "mail"` or `hide = true`. The function’s doc comment becomes the command’s description. Its arguments become the command’s arguments and options, which take their help from their doc comments and accept clap’s `#[arg(..)]` options.

Some arguments come from Laravel instead of the command line. A command function may take one `&mut Console`, one `&Application`, and any number of `Inject<T>` services and `Section<T>` config sections, and Laravel resolves them when the command runs. [`Commands::discover`](struct.Commands.md#method.discover "method laravel::console::Commands::discover") registers the command functions in the `app` crate.

``` rust
use laravel::console::{Console, command};

/// Greet someone by name.
#[command("greet", visible_alias = "hello")]
async fn greet(
    /// The person to greet.
    name: String,
    /// Shout the greeting.
    #[arg(long)]
    loud: bool,
    console: &mut Console,
) -> laravel::Result<()> {
    let greeting = format!("Hello, {name}!");
    console.line(if loud { greeting.to_uppercase() } else { greeting });

    Ok(())
}

let app = laravel::Application::configure()
    .replace_env(laravel::config::Env::default())
    .with_commands(|commands, _| { commands.add::<greet>(); })
    .create();

laravel::testing::__run(async {
    use laravel::testing::MakesConsoleRequests;

    app.command("hello Taylor --loud")
        .await
        .assert_successful()
        .assert_output_contains("HELLO, TAYLOR!");
});
```

On an impl, the struct derives `clap::Parser` and names the command with `#[command(name = ..)]`. Its `handle` method consumes `self` and takes the same Laravel-provided arguments in any order. The [module example](index.md "mod laravel::console") shows this form. Both forms return `()`, `u8`, `laravel::Result<()>`, or `laravel::Result<u8>`.

The attribute doesn’t support generic functions, impls, or methods. Declare a command function at the top level of a module, not inside another function.

The `long_running` option marks a command that runs until something stops it, as a server or a worker does. Laravel runs such a command without a `command` span, so no span stays open for the life of the process.

The `with_ticks` option also runs the application’s [ticks](../task/struct.Ticks.md "struct laravel::task::Ticks") while the command runs, with [`Host::Command`](../foundation/enum.Host.md#variant.Command "variant laravel::foundation::Host::Command") and the command’s name as their host, and their shutdown ticks once it returns. A command with `with_ticks` is long-running too. On an impl, `long_running` and `with_ticks` are the only options the attribute takes.

``` rust
use laravel::console::command;

/// Fetch new posts from every feed until stopped.
#[command("feeds:watch", with_ticks)]
async fn watch_feeds() {
    std::future::pending::<()>().await;
}
```

A `handle` method that borrows `self`, or that takes an argument Laravel can’t provide, doesn’t compile:

[ⓘ](attr.command.md)

``` rust
use laravel::console::clap;
#[derive(clap::Parser)]
struct Invalid;
#[laravel::console::command]
impl Invalid {
    async fn handle(&self) {}
}
```

[ⓘ](attr.command.md)

``` rust
use laravel::console::clap;
#[derive(clap::Parser)]
struct Invalid;
#[laravel::console::command]
impl Invalid {
    async fn handle(self, request: laravel::http::Request) {}
}
```
