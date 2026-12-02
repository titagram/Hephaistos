> Laravel Rust 0.1.4 · `laravel::console::Console` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/console/struct.Console.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#20)

[laravel](../index.md)::[console](index.md)

# Struct Console 

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#20)

``` rust
pub struct Console { /* private fields */ }
```

A command’s output and interactive input.

Plain lines, markup, and tables go to stdout. Status messages, verbose diagnostics, prompts, and progress go to stderr, so piping a command’s stdout leaves them on the terminal. The console turns off styling for redirected streams, when `NO_COLOR` is set, and in tests. With `-q`, it writes only [`error`](#method.error "method laravel::console::Console::error") messages.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Console"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#280)

### `impl Console`

<a id="method.is_interactive"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#305)

#### `pub fn is_interactive(&self) -> bool`

Whether an interactive terminal is available, for drawing a terminal UI of your own.

Returns `false` in tests, with `--no-interaction`, and when stdin or stderr is redirected. Tests can still answer the built-in prompts with scripted answers when this method returns `false`.

``` rust
if console.is_interactive() {
    // Draw the live dashboard here...
} else {
    console.warn("Run this command in a terminal to see the live dashboard.");
}
```

<a id="method.verbosity"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#321)

#### `pub const fn verbosity(&self) -> Verbosity`

The output level selected by the global `-q` and `-v` flags.

``` rust
use laravel::console::Verbosity;

if console.verbosity() == Verbosity::VeryVerbose {
    // This branch runs at -vv, but not at -vvv...
}
```

<a id="method.is_quiet"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#327)

#### `pub fn is_quiet(&self) -> bool`

Whether `-q` or `--quiet` suppresses all output except errors.

<a id="method.is_verbose"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#333)

#### `pub fn is_verbose(&self) -> bool`

Whether verbose details are enabled, with `-v`, `-vv`, or `-vvv`.

<a id="method.is_very_verbose"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#339)

#### `pub fn is_very_verbose(&self) -> bool`

Whether very verbose details are enabled, with `-vv` or `-vvv`.

<a id="method.is_debug"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#345)

#### `pub fn is_debug(&self) -> bool`

Whether debugging details are enabled, with `-vvv` or higher.

<a id="method.verbose"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#358)

#### `pub fn verbose(&mut self, message: impl AsRef<str>)`

Write a plain diagnostic line to stderr when `-v` or a higher verbosity is set.

``` rust
console.verbose("Reading configuration...");
console.very_verbose("Checking each configuration entry...");
console.debug("Configuration loaded from .env");
```

<a id="method.very_verbose"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#363)

#### `pub fn very_verbose(&mut self, message: impl AsRef<str>)`

Write a plain diagnostic line to stderr when `-vv` or a higher verbosity is set.

<a id="method.debug"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#368)

#### `pub fn debug(&mut self, message: impl AsRef<str>)`

Write a plain diagnostic line to stderr when `-vvv` or more is set.

<a id="method.line"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#381)

#### `pub fn line(&mut self, message: impl AsRef<str>)`

Write a line to stdout as given, without adding styling or removing escape sequences.

`-q` suppresses it. To color a line yourself, you may format it with the `console` crate:

``` rust
console.line(console::style("Hello!").cyan().bold().to_string());
```

<a id="method.markup"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#411)

#### `pub fn markup(&mut self, message: impl AsRef<str>)`

Write inline styled markup to stdout, followed by a newline.

A tag sets the `fg`, `bg`, and `options` attributes, and `</>` closes it. A nested tag inherits the outer tag’s formatting and restores it when it closes. Colors may be ANSI names, Tailwind CSS v4.3.3 shades such as `sky-400`, or `#rgb` and `#rrggbb` values. The options are `bold`, `underscore`, `blink`, `reverse`, and `conceal`. Pass interpolated or untrusted text through [`escape_markup`](fn.escape_markup.md "fn laravel::console::escape_markup").

An unknown or invalid tag appears in the output as written, and so does its matching `</>`. An unmatched `</>` also appears as written. Styles that are still open at the end of the message end with it. Write `\<` for a literal `<` and `\\` for a literal `\`. The method removes raw terminal escape sequences and control characters other than newlines and tabs.

Captured, redirected, `NO_COLOR`, and `TERM=dumb` output leaves out the recognized tags and their styling. `-q` suppresses the line, as it does for [`line`](#method.line "method laravel::console::Console::line").

Tag names and attributes are case-sensitive, but hex colors aren’t. A terminal without true color gets the nearest 256-color or ANSI color. `conceal` hides text only on the screen, so don’t use it to protect secrets.

``` rust
console.markup("<fg=sky-400>Hello, Taylor.</>");
console.markup("<fg=black;bg=cyan> Notice </> <fg=emerald-400;options=bold>Ready</>");
```

<a id="method.new_line"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#424)

#### `pub fn new_line(&mut self)`

Write a blank line to stdout.

``` rust
console.info("Import complete.");
console.new_line();
console.line("Next steps...");
```

<a id="method.info"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#431)

#### `pub fn info(&mut self, message: impl AsRef<str>)`

Write an informational message to stderr, marked with a blue dot on a terminal.

Tests and redirected stderr get the message as a plain line. `-q` suppresses it.

<a id="method.success"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#444)

#### `pub fn success(&mut self, message: impl AsRef<str>)`

Write a success message to stderr, marked with a green solid diamond on a terminal.

Tests and redirected stderr get the message as a plain line. `-q` suppresses it.

``` rust
console.success("Application installed.");
```

<a id="method.step"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#457)

#### `pub fn step(&mut self, message: impl AsRef<str>)`

Write a step of a longer task to stderr, marked with a green hollow diamond on a terminal.

Tests and redirected stderr get the message as a plain line. `-q` suppresses it.

``` rust
console.step("Installing dependencies...");
```

<a id="method.warn"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#464)

#### `pub fn warn(&mut self, message: impl AsRef<str>)`

Write a warning to stderr, marked with an amber triangle on a terminal.

Tests and redirected stderr get the message as a plain line. `-q` suppresses it.

<a id="method.error"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#472)

#### `pub fn error(&mut self, message: impl AsRef<str>)`

Write an error to stderr, marked with a rose square on a terminal, even with `-q`.

Tests and redirected stderr get the message as a plain line. Writing an error doesn’t fail the command. To fail the command, return an error or a non-zero status.

<a id="method.note"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#487)

#### `pub fn note(&mut self, title: impl AsRef<str>, message: impl AsRef<str>)`

Write a note to stderr, with the title on one line and the message below it.

On a terminal, the note has the same marker as [`info`](#method.info "method laravel::console::Console::info").

Tests and redirected stderr get plain text. `-q` suppresses it.

``` rust
console.note("Next steps", "Review your configuration, then run the import.");
```

<a id="method.ensure_written"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#511)

#### `pub fn ensure_written(&mut self) -> Result<(), Error>`

Return the error of the first write that failed, such as a broken pipe once nothing reads stdout.

The output methods don’t return errors. After a write to stdout or stderr fails, they skip later writes to that stream, and the command fails with the write error when it returns. A command that writes in a long loop may call this method after each write to stop early.

``` rust
for row in rows {
    console.line(row);
    console.ensure_written()?;
}
```

<a id="errors"></a>

##### [§](#errors)Errors

Fails when a write has failed since the last call. This method returns each failure once. Unless the command handles the error, the command fails with it.

<a id="method.table"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#626)

#### `pub fn table<H, R, C, const N: usize>(&mut self, headers: [H; N], rows: R)`

where H: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>, R: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = [[C; N]](https://doc.rust-lang.org/nightly/std/primitive.array.html)\>, C: [AsRef](https://doc.rust-lang.org/nightly/core/convert/trait.AsRef.html)\<[str](https://doc.rust-lang.org/nightly/std/primitive.str.html)\>,

Write a table with headers and rows to stdout.

Cells may hold Unicode text and newlines. The header and each row are arrays of the same length, so a row with the wrong number of cells doesn’t compile. On a terminal, the table wraps to the terminal’s width. Tests and redirected stdout get the full width of the content. `-q` suppresses the table.

``` rust
console.table(["Name", "Status"], [["Taylor", "Active"], ["Jess", "Pending"]]);
```

Rows with fewer or more cells than the header do not compile:

[ⓘ](struct.Console.md)

``` rust
console.table(["Name", "Status"], [["Taylor"]]);
```

[ⓘ](struct.Console.md)

``` rust
console.table(["Name", "Status"], [["Taylor", "Active", "Extra"]]);
```

<a id="impl-Console-1"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#46)

### `impl Console`

<a id="method.spinner"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#60)

#### `pub fn spinner( &mut self, message: impl Into<String>, ) -> Result<Progress<'_>, Error>`

Start a spinner for work whose length is unknown.

``` rust
let spinner = console.spinner("Connecting...")?;
// Connect to the service here...
spinner.finish("Connected.")?;
```

<a id="errors-1"></a>

##### [§](#errors-1)Errors

Fails when the plain start line can’t be written.

<a id="method.progress"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#71)

#### `pub fn progress( &mut self, total: u64, message: impl Into<String>, ) -> Result<Progress<'_>, Error>`

Start a progress bar that counts up to `total`.

The [`Progress`](struct.Progress.md "struct laravel::console::Progress") documentation has an example.

<a id="errors-2"></a>

##### [§](#errors-2)Errors

Fails when the plain start line can’t be written.

<a id="method.spin"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#98)

#### `pub async fn spin<T, F, Fut>( &mut self, message: impl Into<String>, work: F, ) -> Result<T, Error>`

where F: [FnOnce](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnOnce.html)() -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Show a spinner while an async operation runs, and return the operation’s result.

The operation runs on the command’s task, in its application context. When the operation fails, the spinner ends with `Failed: ` and the error’s message, or with `Cancelled: ` for [`PromptError::Cancelled`](enum.PromptError.md#variant.Cancelled "variant laravel::console::PromptError::Cancelled"). If the future is dropped or the operation panics, the console clears the spinner and writes a cancellation message.

``` rust
let count = console
    .spin("Counting subscribers...", || async {
        // Query the subscribers here...
        Ok(42)
    })
    .await?;

console.info(format!("Found {count} subscribers."));
```

<a id="errors-3"></a>

##### [§](#errors-3)Errors

Returns the operation’s error, or the error from writing a plain start or finish line.

<a id="method.progress_each"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#149)

#### `pub async fn progress_each<I, F, Fut, T>( &mut self, message: impl Into<String>, items: I, work: F, ) -> Result<Vec<T>, Error>`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), \<I as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[IntoIter](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.IntoIter): [ExactSizeIterator](https://doc.rust-lang.org/nightly/core/iter/traits/exact_size/trait.ExactSizeIterator.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), \<I as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item): [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), F: [FnMut](https://doc.rust-lang.org/nightly/core/ops/function/trait.FnMut.html)(\<I as [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\>::[Item](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html#associatedtype.Item), [ProgressUpdate](struct.ProgressUpdate.md)) -\> Fut + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), Fut: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html)\<Output = [Result](https://doc.rust-lang.org/nightly/core/result/enum.Result.html)\<T, [Error](../struct.Error.md)\>\> + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html), T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html),

Run a callback for each item in turn, advancing a progress bar after each one succeeds.

The iterator must know its exact length. Each callback receives the item and a [`ProgressUpdate`](struct.ProgressUpdate.md "struct laravel::console::ProgressUpdate") for changing the label and hint, and it runs in the command’s application context. The method returns the callbacks’ results in input order.

An error stops the loop and ends the bar with `Failed: `, or with `Cancelled: ` for [`PromptError::Cancelled`](enum.PromptError.md#variant.Cancelled "variant laravel::console::PromptError::Cancelled"). A panic or a dropped future cancels the bar.

``` rust
let users = ["Taylor", "Jess"];

let results = console
    .progress_each("Updating users", users, |name, mut progress| async move {
        progress.message(format!("Updating {name}")).hint("Saving profile...");
        // Save the profile here...
        Ok(name.to_uppercase())
    })
    .await?;

assert_eq!(results, ["TAYLOR", "JESS"]);
```

<a id="errors-4"></a>

##### [§](#errors-4)Errors

Returns the first callback error, or the error from writing a plain start or finish line.

<a id="method.progress_group"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/progress.rs#196)

#### `pub fn progress_group( &mut self, message: impl Into<String>, ) -> Result<ProgressGroup<'_>, Error>`

Start a group of progress bars and spinners under one heading.

The [`ProgressGroup`](struct.ProgressGroup.md "struct laravel::console::ProgressGroup") documentation explains how the group’s bars run at once and how the group ends.

<a id="errors-5"></a>

##### [§](#errors-5)Errors

Fails when the plain heading can’t be written.

<a id="impl-Console-2"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#832)

### `impl Console`

<a id="method.ask"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#844)

#### `pub fn ask(&mut self, question: impl Into<String>) -> Prompt<'_, String>`

Ask for a line of text.

Returns a [`Prompt`](struct.Prompt.md "struct laravel::console::Prompt") to set options on and await.

``` rust
let name = console.ask("What is your name?").default("Taylor").await?;

console.info(format!("Hello, {name}!"));
```

<a id="method.password"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#858)

#### `pub fn password(&mut self, question: impl Into<String>) -> PasswordPrompt<'_>`

Ask for a password or other secret, masked as the user types.

Returns a [`PasswordPrompt`](struct.PasswordPrompt.md "struct laravel::console::PasswordPrompt") to set options on and await. It accepts an empty answer unless you call [`required(true)`](struct.PasswordPrompt.md#method.required "method laravel::console::PasswordPrompt::required").

``` rust
let password = console.password("Password?").required(true).await?;
```

<a id="method.confirm"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#874)

#### `pub fn confirm(&mut self, question: impl Into<String>) -> Prompt<'_, bool>`

Ask a yes or no question.

Returns a [`Prompt`](struct.Prompt.md "struct laravel::console::Prompt") to set options on and await. Without interaction, the prompt needs a [`default`](struct.Prompt.md#method.default "method laravel::console::Prompt::default") to return.

``` rust
if console.confirm("Send the emails?").default(false).await? {
    console.info("Sending...");
}
```

<a id="method.choice"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#892)

#### `pub fn choice<T, I, S>( &mut self, question: impl Into<String>, choices: I, ) -> ChoicePrompt<'_, T>`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Choice](struct.Choice.md)\<T\>\>, T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Ask the user to pick one option from a menu.

Returns a [`ChoicePrompt`](struct.ChoicePrompt.md "struct laravel::console::ChoicePrompt") to set options on and await. A menu of strings returns a `String`. For typed values with their own labels and hints, pass [`Choice<T>`](struct.Choice.md "struct laravel::console::Choice") options. Defaults and validators take the option’s value, not its index or label.

``` rust
let queue = console
    .choice("Which queue?", ["default", "high"])
    .default("default")
    .await?;
```

<a id="method.multiselect"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/prompt.rs#918)

#### `pub fn multiselect<T, I, S>( &mut self, question: impl Into<String>, choices: I, ) -> MultiselectPrompt<'_, T>`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[Choice](struct.Choice.md)\<T\>\>, T: [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) + [Eq](https://doc.rust-lang.org/nightly/core/cmp/trait.Eq.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + 'static,

Ask the user to pick any number of options from a menu.

Returns a [`MultiselectPrompt`](struct.MultiselectPrompt.md "struct laravel::console::MultiselectPrompt") to set options on and await. Space toggles an option, and Enter submits the selection. The prompt accepts an empty selection unless you call [`required(true)`](struct.MultiselectPrompt.md#method.required "method laravel::console::MultiselectPrompt::required"). It returns the values in menu order, including in tests and when it returns its defaults.

``` rust
let roles = console
    .multiselect("Roles?", ["admin", "editor"])
    .searchable()
    .default(["editor"])
    .await?;
```

<a id="impl-Console-3"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#438)

### `impl Console`

<a id="method.trap"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#481)

#### `pub fn trap( &self, signals: impl Into<Signals>, callback: impl FnMut(Signal) + Send + 'static, ) -> Result<(), Error>`

Register a synchronous callback for one or more signals during this command.

Callbacks run on the command’s task, in its application context, whenever the command yields, so a slow callback delays the command. Keep the callback short: have it request a stop, and let the command finish the work.

Each call adds to the earlier traps, and every matching callback receives the signal, in the order the traps were registered. A trapped signal doesn’t stop the command or change its exit status, and the operating system may merge repeated signals into one. A callback that panics fails the command, as a panic in the command itself would. The traps end when the command returns, fails, panics, or is cancelled.

A prompt still cancels on Ctrl+C when a trap handles [`Signal::Interrupt`](enum.Signal.md#variant.Interrupt "variant laravel::console::Signal::Interrupt"), so register traps after your prompts. Tests deliver only the signals that [`TestCommand::sends_signal`](../testing/struct.TestCommand.md#method.sends_signal) sends.

``` rust
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, Ordering};
use laravel::console::{Console, Signal, command};

/// Process pending jobs until stopped.
#[command("work")]
async fn work(console: &mut Console) -> laravel::Result<()> {
    let stopping = Arc::new(AtomicBool::new(false));
    let stop = Arc::clone(&stopping);

    console.trap([Signal::Interrupt, Signal::Terminate], move |_| stop.store(true, Ordering::Relaxed))?;

    while !stopping.load(Ordering::Relaxed) {
        tokio::time::sleep(std::time::Duration::from_millis(100)).await;
    }

    Ok(())
}
```

<a id="errors-6"></a>

##### [§](#errors-6)Errors

Fails when no signals are given, when a signal is unsupported or can’t be caught, or when the operating system can’t register the handler.

<a id="method.trap_shutdown"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#517)

#### `pub fn trap_shutdown(&self) -> Result<Shutdown, Error>`

Trap Ctrl+C and, on Unix, `SIGTERM`, returning a [`Shutdown`](struct.Shutdown.md "struct laravel::console::Shutdown") handle you can poll or await to stop a long-running command cleanly.

Unlike [`shutdown`](#method.shutdown "method laravel::console::Console::shutdown"), `trap_shutdown` registers a signal trap on the command, so it works in tests with [`TestCommand::sends_signal`](../testing/struct.TestCommand.md#method.sends_signal) as well.

``` rust
use laravel::console::{Console, command};

/// Process pending items until stopped.
#[command("work")]
async fn work(console: &mut Console) -> laravel::Result<u8> {
    let shutdown = console.trap_shutdown()?;

    while !shutdown.is_requested() {
        tokio::time::sleep(std::time::Duration::from_millis(100)).await;
    }

    Ok(130)
}
```

<a id="errors-7"></a>

##### [§](#errors-7)Errors

Fails when the operating system can’t register the signal handler or the command has already finished.

<a id="method.shutdown"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/signals.rs#542)

#### `pub fn shutdown(&self) -> impl Future<Output = ()> + Send + 'static`

Return a future that completes on Ctrl+C or, on Unix, `SIGTERM`.

The future doesn’t borrow the console, so you may create it before you start a spinner or progress bar and await it alongside async work after your prompts. Tests install no signal handlers, so in a test the future never completes. To run a callback on a signal instead, use [`trap`](#method.trap "method laravel::console::Console::trap").

``` rust
let shutdown = console.shutdown();
let spinner = console.spinner("Syncing invoices...")?;

tokio::select! {
    () = shutdown => {
        spinner.cancel("Sync cancelled.")?;
        return Ok(130);
    }
    () = async { /* Sync the invoices here... */ } => spinner.finish("Invoices synced.")?,
}
```

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-ConsoleInternals-for-Console"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#166)

### `impl ConsoleInternals for Console`

<a id="method.terminal"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#167)

#### `fn terminal() -> Console`

A console writing to the terminal’s stdout and stderr.

<a id="method.captured"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#172)

#### `fn captured() -> Console`

A console capturing stdout and stderr in memory, for tests and scheduled commands.

<a id="method.with_closed_stdout"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#179)

#### `fn with_closed_stdout() -> Console`

A console whose stdout is closed, for testing broken-pipe handling.

<a id="method.is_captured"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#183)

#### `fn is_captured(&self) -> bool`

Whether this console captures output instead of writing to a terminal.

<a id="method.into_output"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#187)

#### `fn into_output(self) -> (String, String)`

Consume a captured console and return `(stdout, stderr)`.

<a id="method.help"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#198)

#### `fn help(&mut self, help: &StyledStr)`

Write formatted clap help text to stdout.

<a id="method.argument_error"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#208)

#### `fn argument_error(&mut self, error: &Error)`

Render a clap argument parsing error to stderr.

<a id="method.usage_error"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#212)

#### `fn usage_error(&mut self, command: &str, message: impl Into<String>) -> u8`

Report arguments that parsed but that `command`‘s handler rejects together, as a parse error with the command’s usage, and return the parse errors’ exit status, 2.

<a id="method.stdout_colors"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#224)

#### `fn stdout_colors(&self) -> Colors`

The color capability of stdout, for help and listings.

<a id="method.muted"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#232)

#### `fn muted(&self, text: &str) -> String`

`text` in the muted tone when stderr shows colors, such as a duration after a message.

<a id="method.blank_stderr_line"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#236)

#### `fn blank_stderr_line(&mut self)`

Write a blank line to stderr, which `-q` suppresses as it does a message, such as to set a message apart from a listing above it.

<a id="method.listing"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#240)

#### `fn listing( &mut self, headers: Vec<&str>, rows: impl IntoIterator<Item = Vec<Cell>>, )`

Render a borderless, padded listing table to stdout.

<a id="method.expect_prompts"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#271)

#### `fn expect_prompts(&mut self, expected: Vec<ExpectedPrompt>)`

Script the prompts a command is expected to ask during a test.

<a id="method.unmet_prompts"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#275)

#### `fn unmet_prompts(&self) -> Vec<String>`

Any scripted prompts that were not asked or did not match.

<a id="impl-Debug-for-Console"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#19)

### `impl Debug for Console`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-console/0.1.4/source/src/console/output.rs#19)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
