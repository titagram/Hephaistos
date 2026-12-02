> Laravel Rust 0.1.4 · `laravel::testing` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/testing/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#1)

[laravel](../index.md)

# Module testing 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/testing.rs#1)

Tools for testing an application without starting a server.

Most application tests send a request to the application and check its response. Write tests with [`#[laravel::test]`](../attr.test.md "attr laravel::test"). A test that takes an [`Application`](../foundation/struct.Application.md "struct laravel::foundation::Application") gets a fresh application of its own and runs inside it. Import [`prelude`](prelude/index.md "mod laravel::testing::prelude") to bring in the traits that give the application its test methods:

- [`MakesHttpRequests`](trait.MakesHttpRequests.md "trait laravel::testing::MakesHttpRequests") sends requests through middleware, routing, and error handling without opening a socket, and returns a [`TestResponse`](struct.TestResponse.md "struct laravel::testing::TestResponse") with assertions.
- [`MakesConsoleRequests`](trait.MakesConsoleRequests.md "trait laravel::testing::MakesConsoleRequests") runs console commands and captures their output.
- [`RunsJobs`](trait.RunsJobs.md "trait laravel::testing::RunsJobs") runs one attempt of a queued job, or one method of a batch callback.
- [`RunsWorkflows`](trait.RunsWorkflows.md "trait laravel::testing::RunsWorkflows") runs a workflow until it finishes or suspends, and lets the test resume it.
- [`InteractsWithDatabase`](trait.InteractsWithDatabase.md "trait laravel::testing::InteractsWithDatabase") asserts what a test left in the database.

[`Application`](../foundation/struct.Application.md "struct laravel::foundation::Application") also has methods of its own for tests. [`travel`](../foundation/struct.Application.md#method.travel "method laravel::foundation::Application::travel") and the other time-travel methods move the application’s clock, [`swap`](../foundation/struct.Application.md#method.swap "method laravel::foundation::Application::swap") replaces a service with a fake, and [`listener`](../foundation/struct.Application.md#method.listener "method laravel::foundation::Application::listener") runs one event listener.

``` rust
use laravel::testing::prelude::*;

app.get("/").await.assert_ok().assert_see("Welcome");

app.post("/users")
    .json(serde_json::json!({ "name": "Taylor" }))
    .await
    .assert_redirect_to_route(users::show, 1);
```

To learn how to configure tests, refresh the database between them, and use fakes, check out the [testing guide](../../manual/testing.md).

<a id="modules"></a>

## Modules

[prelude](prelude/index.md)  
The imports most tests need.

<a id="structs"></a>

## Structs

[AssertableJson](struct.AssertableJson.md)  
JSON under test, which [`TestResponse::assert_json_matches`](struct.TestResponse.md#method.assert_json_matches "method laravel::testing::TestResponse::assert_json_matches") passes to its closure.

[DatabaseAssertion](struct.DatabaseAssertion.md)  
A database assertion, from [`InteractsWithDatabase`](trait.InteractsWithDatabase.md "trait laravel::testing::InteractsWithDatabase").

[TestCallback](struct.TestCallback.md)  
A [callback](../queue/attr.callback.md "attr laravel::queue::callback") to call in a test, from [`RunsJobs::callback`](trait.RunsJobs.md#tymethod.callback "method laravel::testing::RunsJobs::callback").

[TestCommand](struct.TestCommand.md)  
A command to run, from [`MakesConsoleRequests`](trait.MakesConsoleRequests.md "trait laravel::testing::MakesConsoleRequests").

[TestCommandResult](struct.TestCommandResult.md)  
How a command ended, with assertions.

[TestJob](struct.TestJob.md)  
One attempt of a job, from [`RunsJobs::job`](trait.RunsJobs.md#tymethod.job "method laravel::testing::RunsJobs::job").

[TestJobResult](struct.TestJobResult.md)  
How one attempt of a job ended, with assertions.

[TestRequest](struct.TestRequest.md)  
A request to send to the application, from [`MakesHttpRequests`](trait.MakesHttpRequests.md "trait laravel::testing::MakesHttpRequests").

[TestResponse](struct.TestResponse.md)  
The application’s response to a [`TestRequest`](struct.TestRequest.md "struct laravel::testing::TestRequest"), with assertions.

[TestRun](struct.TestRun.md)  
A run that a test started with [`RunsWorkflows::workflow`](trait.RunsWorkflows.md#tymethod.workflow "method laravel::testing::RunsWorkflows::workflow").

[TestWorkflow](struct.TestWorkflow.md)  
A run about to start, from [`RunsWorkflows::workflow`](trait.RunsWorkflows.md#tymethod.workflow "method laravel::testing::RunsWorkflows::workflow").

<a id="traits"></a>

## Traits

[InteractsWithDatabase](trait.InteractsWithDatabase.md)  
Asserts what a test left in the database, such as the rows a request inserted.

[MakesConsoleRequests](trait.MakesConsoleRequests.md)  
Runs the application’s console commands in tests and captures their output.

[MakesHttpRequests](trait.MakesHttpRequests.md)  
Sends requests to the application in tests, without opening a socket.

[RunsJobs](trait.RunsJobs.md)  
Runs one attempt of a queued job, or one method of a batch callback, in the test’s process, without a queue or a worker.

[RunsWorkflows](trait.RunsWorkflows.md)  
Runs a workflow in the test’s process, without a queue or a worker.
