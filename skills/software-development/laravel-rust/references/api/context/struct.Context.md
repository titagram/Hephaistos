> Laravel Rust 0.1.4 · `laravel::context::Context` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/context/struct.Context.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#44)

[laravel](../index.md)::[context](index.md)

# Struct Context 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#44)

``` rust
pub struct Context { /* private fields */ }
```

The context of one unit of work: a request, a console command, a job, or work run with `Application::scope`.

Helpers find the context of the task they run in, so you rarely touch a `Context` yourself. To carry the context into a task spawned with `tokio::spawn`, get it with [`Context::current`](#method.current "associated function laravel::context::Context::current") and wrap the task’s future with [`Context::scope`](#method.scope "method laravel::context::Context::scope").

Clones share one context, including its memoized values and the values you [`add`](fn.add.md "fn laravel::context::add").

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#180)

### `impl Context`

<a id="method.current"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#208)

#### `pub fn current() -> Option<Context>`

Returns the context of the current task, or `None` outside the application, such as in a task spawned with `tokio::spawn`.

<a id="method.scope"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#254)

#### `pub fn scope<F>(self, future: F) -> impl Future<Output = <F as Future>::Output>`

where F: [Future](https://doc.rust-lang.org/nightly/core/future/future/trait.Future.html),

Returns a future that runs `future` in this context, so helpers work inside it.

[`laravel::task::spawn`](../task/fn.spawn.md "fn laravel::task::spawn") does this for you and also carries the tracing span. To use `tokio::spawn` directly, wrap the task’s future. The task shares the context, so [`once`](../fn.once.md "fn laravel::once") still computes each value once. `scope` doesn’t carry the tracing span, so instrument the future yourself:

``` rust
use laravel::context::Context;
use tracing::Instrument;

let context = Context::current().expect("handling a request");

let task = context.scope(async {
    let url = laravel::url::to("/users");
    // ...
});

tokio::spawn(task.instrument(tracing::Span::current()));
```

<a id="method.is_request"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#267)

#### `pub fn is_request(&self) -> bool`

Returns whether this context belongs to an HTTP request, rather than to a command, a job, or `Application::scope`.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#43)

### `impl Clone for Context`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#43)

#### `fn clone(&self) -> Context`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#573)

### `impl Debug for Context`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#574)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Internals-for-Context"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#394)

### `impl Internals for Context`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#395)

#### `fn new(app: Arc<App>, request: Option<RequestState>) -> Context`

A context of the application `app`, for the request `request` or outside any request.

<a id="method.fresh"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#414)

#### `fn fresh(&self) -> Context`

A new context for the same application, in this context’s database transaction, so a job run now with `dispatch_sync` sees its caller’s rows.

<a id="method.of_application"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#422)

#### `fn of_application(&self) -> Context`

A new context of the same application, outside any request, as `Application::scope` makes. The scheduler runs each task in one.

<a id="method.expect"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#427)

#### `fn expect(helper: &str) -> Context`

The context of the current task. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/context/trait.Internals.html#tymethod.expect)

<a id="method.expect_for"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#436)

#### `fn expect_for(helper: &str, caller: &'static Location<'static>) -> Context`

The context of the current task, for a helper that `caller` called. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/context/trait.Internals.html#tymethod.expect_for)

<a id="method.sync_scope"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#440)

#### `fn sync_scope<R>(self, function: impl FnOnce() -> R) -> R`

Runs `function` in this context, so helpers work inside it. This is [`Context::scope`](#method.scope "method laravel::context::Context::scope") for code that isn’t a future.

<a id="method.without_database_transaction"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#450)

#### `fn without_database_transaction(self) -> Context`

This context outside its database transaction, for work that outlives the code that opened it.

<a id="method.config"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#455)

#### `fn config(&self) -> &Arc<Config> ⓘ`

The application’s configuration.

<a id="method.encrypter"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#459)

#### `fn encrypter(&self) -> Result<&Encrypter, Error>`

The application’s encrypter. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/context/trait.Internals.html#tymethod.encrypter)

<a id="method.services"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#463)

#### `fn services(&self) -> &Services`

The application’s container.

<a id="method.part"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#467)

#### `fn part<T>(&self) -> &T`

where T: [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

What the framework built for the application under the type `T`, such as its route table. [Read more](https://docs.rs/laravel-rust-workflow/0.1.4/x86_64-unknown-linux-gnu/laravel/context/trait.Internals.html#tymethod.part)

<a id="method.report"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#471)

#### `fn report(&self, error: Error)`

Reports `error` to the application’s reporter, and records it for the request’s test response.

<a id="method.report_rendered"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#485)

#### `fn report_rendered(&self, error: &Error)`

Report an error the console has already shown, so console log channels skip it.

<a id="method.background"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#489)

#### `fn background(&self) -> Option<Background>`

A guard for background work, which shutdown waits for. `None` once shutdown no longer waits.

<a id="method.committed_work"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#494)

#### `fn committed_work(&self) -> Option<Background>`

A guard for work that runs after a database transaction commits, which shutdown waits for.

<a id="method.host"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#498)

#### `fn host(&self) -> Option<&Host>`

The kind of process that runs the application, or `None` before a server, worker, or command that runs ticks starts.

<a id="method.shutdown"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#502)

#### `fn shutdown(&self) -> impl Future<Output = ()> + Send + 'static`

Resolves once the application starts shutting down.

<a id="method.cutting_off"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#506)

#### `fn cutting_off(&self) -> impl Future<Output = ()> + Send + 'static`

Resolves at the shutdown deadline, when handlers and response bodies must stop.

<a id="method.request"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#510)

#### `fn request(&self) -> Option<&RequestState>`

The state of the request this context belongs to, or `None` outside a request.

<a id="method.origin"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#514)

#### `fn origin(&self) -> &str`

The request’s origin, such as `https://example.com`, or the configured `app.url` outside a request.

<a id="method.local"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#521)

#### `fn local<T>(&self) -> Arc<T> ⓘ`

where T: [Default](https://doc.rust-lang.org/nightly/core/default/trait.Default.html) + [Send](https://doc.rust-lang.org/nightly/core/marker/trait.Send.html) + [Sync](https://doc.rust-lang.org/nightly/core/marker/trait.Sync.html) + 'static,

The context’s own `T`, created the first time it’s asked for. The cache keeps its memoized values here, for example.

<a id="method.values"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#525)

#### `fn values(&self) -> Arc<Values> ⓘ`

The values the context carries, which `laravel::context::add` and its siblings change.

<a id="method.restore_values"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#529)

#### `fn restore_values(&self, logged: Map<String, Value>, hidden: Map<String, Value>)`

Replaces the values the context carries, as a queued job does with the values of its dispatcher.

<a id="method.database_routing"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/context/mod.rs#534)

#### `fn database_routing(&self, id: u64) -> Arc<RoutingState> ⓘ`

The context’s read and write routing for the database connection `id`.
