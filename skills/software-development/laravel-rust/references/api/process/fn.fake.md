> Laravel Rust 0.1.4 · `laravel::process::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/process/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#42)

[laravel](../index.md)::[process](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/process/fake.rs#42)

``` rust
pub fn fake() -> ProcessFake
```

Fake this application’s processes, so that no process runs and the fake records each one.

Every process gets an empty, successful result unless a [`with`](struct.ProcessFake.md#method.with "method laravel::process::ProcessFake::with") pattern matches its command. Keep the returned handle alive while the test exercises the application. Dropping the handle lets processes run again, or makes an enclosing fake active again. HTTP requests, console commands, and application scopes in the same application share the fake, and separate applications never share fake state.

<a id="panics"></a>

## [§](#panics)Panics

Panics if called outside a request, a command, or `Application::scope`.

``` rust
use laravel::{Application, process};

let app = Application::configure()
    .replace_env(laravel::config::Env::default())
    .create();

laravel::testing::__run(app.scope(async || {
    let processes = process::fake().with("git *", "main\n");

    let branch = process::run(["git", "branch", "--show-current"]).await.unwrap();

    assert_eq!(branch.output(), "main\n");
    processes.assert_ran("git branch --show-current");
}));
```
