> Laravel Rust 0.1.4 · `laravel::testing::MakesConsoleRequests` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/trait.MakesConsoleRequests.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#52)

[laravel](../index.md)::[testing](index.md)

# Trait MakesConsoleRequests 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#52)

``` rust
pub trait MakesConsoleRequests {
    // Required methods
    fn command(&self, command: &str) -> TestCommand;
    fn command_args<I, S>(&self, arguments: I) -> TestCommand
       where I: IntoIterator<Item = S>,
             S: Into<OsString>;
}
```

Runs the application’s console commands in tests and captures their output.

Each method returns a [`TestCommand`](struct.TestCommand.md "struct laravel::testing::TestCommand"). Await it to run the command and get its result.

``` rust
use laravel::console::{Console, clap};
use laravel::testing::MakesConsoleRequests;

#[derive(clap::Parser)]
#[command(name = "greet")]
struct Greet {
    name: String,
}

#[laravel::console::command]
impl Greet {
    async fn handle(self, console: &mut Console) -> laravel::Result<()> {
        console.line(format!("Hello, {}!", self.name));

        Ok(())
    }
}

let app = laravel::Application::configure()
    .replace_env(laravel::config::Env::default())
    .with_commands(|commands, _| {
        commands.add::<Greet>();
    })
    .create();

laravel::testing::__run(async {
    app.command("greet 'Taylor Otwell'")
        .await
        .assert_successful()
        .assert_output_contains("Hello, Taylor Otwell!");
});
```

Commands run in the test’s process. They don’t install logging, handle process signals, or export `.env` to the process environment. Otherwise they do their normal work, including writing files. Framework commands such as `migrate` run the same way. The exception is `serve`, which needs the application’s binary, so only `serve --help` works in a test.

<a id="required-methods"></a>

## Required Methods

<a id="tymethod.command"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#62)

#### `fn command(&self, command: &str) -> TestCommand`

Run a command line, such as `"greet 'Taylor Otwell'"`.

The line is split into arguments at spaces, and quotes and backslash escapes work as they do in a shell. No shell runs, so variables and command substitutions stay as written.

<a id="panics"></a>

##### [§](#panics)Panics

Panics when the command line has an unmatched quote or escape.

<a id="tymethod.command_args"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#69)

#### `fn command_args<I, S>(&self, arguments: I) -> TestCommand`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\>,

Run a command with exact arguments, starting with its name, such as `["import", "data/users.csv"]`.

The arguments may be OS strings, so a test can pass a file path that isn’t valid UTF-8.

<a id="dyn-compatibility"></a>

## Dyn Compatibility

This trait is **not** [dyn compatible](https://doc.rust-lang.org/nightly/reference/items/traits.html#dyn-compatibility).

*In older versions of Rust, dyn compatibility was called "object safety".*

<a id="implementors"></a>

## Implementors

<a id="implementors-list"></a>

<a id="impl-MakesConsoleRequests-for-Application"></a>

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing/console.rs#75)

### `impl MakesConsoleRequests for Application`
