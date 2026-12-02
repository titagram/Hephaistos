> Laravel Rust 0.1.4 · `laravel::queue::Pushed` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/struct.Pushed.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#403)

[laravel](../index.md)::[queue](index.md)

# Struct Pushed 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#403)

``` rust
pub struct Pushed<J> { /* private fields */ }
```

A job that a [`QueueFake`](struct.QueueFake.md "struct laravel::queue::QueueFake") recorded, decoded as a worker would read it.

`Pushed<J>` dereferences to the job. Its own methods, such as `connection`, `queue`, `delay`, and `chain`, take precedence over job methods with the same names, so call those job methods through [`job`](#method.job "method laravel::queue::Pushed::job"). Reading the job’s fields works directly.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Pushed%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#427)

### impl\<J\> [Pushed](struct.Pushed.md)\<J\>

<a id="method.job"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#429)

#### `pub fn job(&self) -> &J`

The job.

<a id="method.id"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#434)

#### `pub const fn id(&self) -> JobId`

The job’s ID.

<a id="method.connection"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#439)

#### `pub fn connection(&self) -> &str`

The connection the job was dispatched to, such as `database`.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#444)

#### `pub fn queue(&self) -> &str`

The queue the job was dispatched to, such as `default`.

<a id="method.delay"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#452)

#### `pub fn delay(&self) -> ExactDuration`

How long the job was delayed from when it was pushed.

The returned duration compares equal to the span or duration you dispatched the job with, as in `job.delay() == 5.minutes()`.

<a id="method.chain"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#457)

#### `pub const fn chain(&self) -> &JobList`

The jobs chained after this job, in the order they’ll run.

<a id="method.chain_catch"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#462)

#### `pub const fn chain_catch(&self) -> &CallbackList`

The callbacks that this job’s chain calls if a job in the chain fails for good.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-Pushed%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#413)

### impl\<J\> [Clone](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html) for [Pushed](struct.Pushed.md)\<J\>

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#414)

#### `fn clone(&self) -> Pushed<J>`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-Pushed%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#402)

### impl\<J\> [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html) for [Pushed](struct.Pushed.md)\<J\>

where J: [Debug](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html),

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#402)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Deref-for-Pushed%3CJ%3E"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#685)

### impl\<J\> [Deref](https://doc.rust-lang.org/nightly/core/ops/deref/trait.Deref.html) for [Pushed](struct.Pushed.md)\<J\>

<a id="associatedtype.Target"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#686)

#### `type Target = J`

The resulting type after dereferencing.

<a id="method.deref"></a>

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#688)

#### `fn deref(&self) -> &J`

Dereferences the value.
