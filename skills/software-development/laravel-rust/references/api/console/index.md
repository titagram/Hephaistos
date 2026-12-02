> Laravel Rust 0.1.4 · `laravel::console` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/console.rs#1)

[laravel](../index.md)

# Module console 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/console.rs#1)

Write commands for jobs you run from a terminal or a scheduler, such as a nightly import or a one-off cleanup.

[`command`](attr.command.md "attr laravel::console::command") turns an async function or a clap struct into a [`Command`](trait.Command.md "trait laravel::console::Command"), which you register in [`Commands`](struct.Commands.md "struct laravel::console::Commands"). While the command runs, its [`Console`](struct.Console.md "struct laravel::console::Console") writes output, prompts for input, shows progress, and traps signals. To learn more, check out the [console guide](../../manual/console.md).

``` rust
use laravel::console::{Console, clap};
use laravel::container::Inject;

struct Greetings {
    salutation: &'static str,
}

/// Greet someone by name.
#[derive(clap::Parser)]
#[command(name = "greet")]
struct Greet {
    /// The person to greet.
    name: String,
}

#[laravel::console::command]
impl Greet {
    async fn handle(self, console: &mut Console, greetings: Inject<Greetings>) -> laravel::Result<()> {
        console.info(format!("{}, {}!", greetings.salutation, self.name));

        Ok(())
    }
}

let app = laravel::Application::configure()
    .replace_env(laravel::config::Env::default())
    .with_services(|services| { services.instance(Greetings { salutation: "Hello" }); })
    .with_commands(|commands, _| { commands.add::<Greet>(); })
    .create();

laravel::testing::__run(async {
    use laravel::testing::MakesConsoleRequests;

    app.command("greet Taylor")
        .await
        .assert_successful()
        .assert_error_output_contains("Hello, Taylor!");
});
```

A command that returns `()` or `Ok(())` exits with status `0`, and one that returns a `u8` exits with that status. When a command returns an error or panics, the console prints the message and its causes to stderr, joined with `: `. Laravel then reports the error through the application’s error handler, and the command exits with status `1`. The built-in `stdout` and `stderr` log channels skip an error that the console already printed.

Invalid arguments exit with status `2`, and a returned [`PromptError::Cancelled`](enum.PromptError.md#variant.Cancelled "variant laravel::console::PromptError::Cancelled") exits with status `130`. When nothing reads the output, as in `route:list | head`, the command stops without printing an error and exits with status `141`, the status that `SIGPIPE` gives.

With `--json`, an empty listing, such as `route:list --json`, writes `[]` to stdout. Without `--json`, an empty listing writes a message to stderr and nothing to stdout.

<a id="modules"></a>

## Modules

[clap](https://docs.rs/laravel-rust/0.1.4/laravel/console/clap/index.html)  
The clap crate, re-exported so commands can define their arguments without depending on clap directly.

<a id="structs"></a>

## Structs

[Choice](struct.Choice.md)  
A menu option for [`Console::choice`](struct.Console.md#method.choice "method laravel::console::Console::choice") and [`Console::multiselect`](struct.Console.md#method.multiselect "method laravel::console::Console::multiselect").

[ChoicePrompt](struct.ChoicePrompt.md)  
A menu that returns one option’s value, from [`Console::choice`](struct.Console.md#method.choice "method laravel::console::Console::choice").

[Commands](struct.Commands.md)  
The commands that service providers and the application register.

[Console](struct.Console.md)  
A command’s output and interactive input.

[MultiselectPrompt](struct.MultiselectPrompt.md)  
A menu that returns the values of any number of options in menu order, from [`Console::multiselect`](struct.Console.md#method.multiselect "method laravel::console::Console::multiselect").

[PasswordPrompt](struct.PasswordPrompt.md)  
A prompt for masked text, from [`Console::password`](struct.Console.md#method.password "method laravel::console::Console::password").

[Progress](struct.Progress.md)  
A spinner or progress bar on stderr, from [`Console::spinner`](struct.Console.md#method.spinner "method laravel::console::Console::spinner") or [`Console::progress`](struct.Console.md#method.progress "method laravel::console::Console::progress").

[ProgressGroup](struct.ProgressGroup.md)  
Progress bars and spinners shown together under one heading, from [`Console::progress_group`](struct.Console.md#method.progress_group "method laravel::console::Console::progress_group").

[ProgressUpdate](struct.ProgressUpdate.md)  
A handle for changing the label and hint of the bar that [`Console::progress_each`](struct.Console.md#method.progress_each "method laravel::console::Console::progress_each") advances.

[Prompt](struct.Prompt.md)  
A text or confirmation prompt from [`Console::ask`](struct.Console.md#method.ask "method laravel::console::Console::ask") or [`Console::confirm`](struct.Console.md#method.confirm "method laravel::console::Console::confirm").

[Shutdown](struct.Shutdown.md)  
A handle returned by [`Console::trap_shutdown`](struct.Console.md#method.trap_shutdown "method laravel::console::Console::trap_shutdown") that reports when Ctrl+C or `SIGTERM` has been received.

[Signals](struct.Signals.md)  
One or more signals accepted by [`Console::trap`](struct.Console.md#method.trap "method laravel::console::Console::trap").

<a id="enums"></a>

## Enums

[PromptError](enum.PromptError.md)  
Why a prompt returned no answer.

[Signal](enum.Signal.md)  
An operating-system signal a command can trap.

[Verbosity](enum.Verbosity.md)  
How much a command writes, selected by the global `-q` and `-v` flags.

<a id="traits"></a>

## Traits

[Command](trait.Command.md)  
A command that parses its arguments with clap.

[CommandResult](trait.CommandResult.md)  
What a command function or a command struct’s `handle` method may return.

[Suggest](trait.Suggest.md)  
Autocomplete suggestions for [`Prompt::autocomplete`](struct.Prompt.md#method.autocomplete "method laravel::console::Prompt::autocomplete").

<a id="functions"></a>

## Functions

[commands](fn.commands.md)  
The current application’s console definition, with every registered command.

[escape_markup](fn.escape_markup.md)  
Escape literal text for interpolation into [`Console::markup`](struct.Console.md#method.markup "method laravel::console::Console::markup").

<a id="attributes"></a>

## Attribute Macros

[command](attr.command.md)  
Turn an async function into a command, or implement [`Command`](trait.Command.md "trait laravel::console::Command") from a command struct’s async `handle` method.
