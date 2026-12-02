> Laravel Rust 0.1.4 · `laravel::config::queue::SqsQueue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/struct.SqsQueue.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#446)

[laravel](../../index.md)::[config](../index.md)::[queue](index.md)

# Struct SqsQueue 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#446)

``` rust
pub struct SqsQueue {
    pub region: Option<String>,
    pub prefix: String,
    pub suffix: String,
    pub queue: String,
    pub endpoint: Option<String>,
    pub credentials: Option<AwsCredentials>,
    pub overflow: Option<SqsOverflow>,
}
```

A connection that keeps jobs in Amazon SQS queues, with the `sqs` driver. Needs the `sqs` feature.

Each queue name is an SQS queue. The queue’s URL is `prefix`, a slash, the name, and then `suffix`, such as `https://sqs.us-east-1.amazonaws.com/123456789012/emails-production`. Without a `prefix`, the connection looks up the URL by the queue’s name. A name that’s already a URL is used as it is.

``` rust
use laravel::config::queue::SqsQueue;

let queue = SqsQueue::new()
    .region("eu-west-1")
    .prefix("https://sqs.eu-west-1.amazonaws.com/123456789012")
    .suffix("-production")
    .queue("emails");
```

A job’s attempt number is SQS’s approximate receive count, so a job can occasionally run once more or once less than its allowed tries. A release or backoff ends at most 12 hours after the worker took the job. The `queue:clear` command purges the queue, which SQS allows once a minute per queue.

<a id="fields"></a>

## Fields

<a id="structfield.region"></a>

[§](#structfield.region)`region: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

The AWS region, or `None` for the region that the AWS SDK finds, such as from `AWS_REGION`.

<a id="structfield.prefix"></a>

[§](#structfield.prefix)`prefix: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The start of every queue’s URL, up to the queue’s name, or empty to look up URLs by name.

<a id="structfield.suffix"></a>

[§](#structfield.suffix)`suffix: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The text added to the end of every queue’s name, such as an environment’s name.

<a id="structfield.queue"></a>

[§](#structfield.queue)`queue: `[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)

The queue that jobs join when they don’t name one.

<a id="structfield.endpoint"></a>

[§](#structfield.endpoint)`endpoint: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>String</code>](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)`>`

Another SQS endpoint, such as a local emulator’s `http://localhost:4566`.

<a id="structfield.credentials"></a>

[§](#structfield.credentials)`credentials: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>AwsCredentials</code>](struct.AwsCredentials.md)`>`

An access key, or `None` for the credentials that the AWS SDK finds, such as an instance’s role.

<a id="structfield.overflow"></a>

[§](#structfield.overflow)`overflow: `[<code>Option</code>](https://doc.rust-lang.org/nightly/core/option/enum.Option.html)`<`[<code>SqsOverflow</code>](struct.SqsOverflow.md)`>`

Where payloads too large for an SQS message are kept, or `None` to make dispatching them fail.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-SqsQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#466)

### `impl SqsQueue`

<a id="method.new"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#470)

#### `pub fn new() -> SqsQueue`

Returns a connection that uses the AWS SDK’s region and credentials, looks up queue URLs by name, and uses the `default` queue.

<a id="method.from_env"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#493)

#### `pub fn from_env(env: &Env) -> SqsQueue`

Returns a connection that reads these variables when they’re set:

| Variable                                                          | Setting                                                                 |
|-------------------------------------------------------------------|-------------------------------------------------------------------------|
| `AWS_DEFAULT_REGION`                                              | `region`                                                                |
| `SQS_PREFIX`                                                      | `prefix`                                                                |
| `SQS_SUFFIX`                                                      | `suffix`                                                                |
| `SQS_QUEUE`                                                       | `queue`                                                                 |
| `AWS_ENDPOINT_URL_SQS`                                            | `endpoint`                                                              |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` | `credentials`, when both the key and the secret are set                 |
| `SQS_OVERFLOW_ENABLED`, `SQS_OVERFLOW_STORE`                      | `overflow`, in the named cache store or the default store, when enabled |

<a id="method.region"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#520)

#### `pub fn region(self, region: impl Into<String>) -> SqsQueue`

Sets the AWS region.

<a id="method.prefix"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#528)

#### `pub fn prefix(self, prefix: impl Into<String>) -> SqsQueue`

Sets the start of every queue’s URL, such as `https://sqs.us-east-1.amazonaws.com/123456789012`.

<a id="method.suffix"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#535)

#### `pub fn suffix(self, suffix: impl Into<String>) -> SqsQueue`

Sets the text added to the end of every queue’s name.

<a id="method.queue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#542)

#### `pub fn queue(self, queue: impl Into<String>) -> SqsQueue`

Sets the queue that jobs join when they don’t name one.

<a id="method.endpoint"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#549)

#### `pub fn endpoint(self, endpoint: impl Into<String>) -> SqsQueue`

Sends requests to another endpoint, such as a local emulator.

<a id="method.overflow"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#556)

#### `pub fn overflow(self, overflow: SqsOverflow) -> SqsQueue`

Keeps payloads that are too large for an SQS message in a cache store.

<a id="method.credentials"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#564)

#### `pub fn credentials( self, key: impl Into<String>, secret: impl Into<String>, ) -> SqsQueue`

Signs requests with the given access key, instead of the credentials that the AWS SDK finds.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Clone-for-SqsQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#445)

### `impl Clone for SqsQueue`

<a id="method.clone"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#445)

#### `fn clone(&self) -> SqsQueue`

Returns a duplicate of the value. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#tymethod.clone)

<a id="method.clone_from"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/142757 "Tracking issue for const_clone")) · [Source](https://doc.rust-lang.org/nightly/src/core/clone.rs.html#245-247)

#### `fn clone_from(&mut self, source: &Self)`

Performs copy-assignment from `source`. [Read more](https://doc.rust-lang.org/nightly/core/clone/trait.Clone.html#method.clone_from)

<a id="impl-Debug-for-SqsQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#445)

### `impl Debug for SqsQueue`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#445)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)

<a id="impl-Default-for-SqsQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#574)

### `impl Default for SqsQueue`

<a id="method.default"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#575)

#### `fn default() -> SqsQueue`

Returns the “default value” for a type. [Read more](https://doc.rust-lang.org/nightly/core/default/trait.Default.html#tymethod.default)

<a id="impl-Eq-for-SqsQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#445)

### `impl Eq for SqsQueue`

<a id="impl-From%3CSqsQueue%3E-for-ConnectionConfig"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#205)

### `impl From<SqsQueue> for ConnectionConfig`

<a id="method.from"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#206)

#### `fn from(queue: SqsQueue) -> ConnectionConfig`

Converts to this type from the input type.

<a id="impl-PartialEq-for-SqsQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#445)

### `impl PartialEq for SqsQueue`

<a id="method.eq"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#445)

#### `fn eq(&self, other: &SqsQueue) -> bool`

Equality operator `==`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#tymethod.eq)

<a id="method.ne"></a>

1.0.0 (const: [unstable](https://github.com/rust-lang/rust/issues/143800 "Tracking issue for const_cmp")) · [Source](https://doc.rust-lang.org/nightly/src/core/cmp.rs.html#278)

#### `fn ne(&self, other: &Rhs) -> bool`

Inequality operator `!=`. [Read more](https://doc.rust-lang.org/nightly/core/cmp/trait.PartialEq.html#method.ne)

<a id="impl-StructuralPartialEq-for-SqsQueue"></a>

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/queue.rs#445)

### `impl StructuralPartialEq for SqsQueue`
