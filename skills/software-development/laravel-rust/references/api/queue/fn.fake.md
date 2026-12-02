> Laravel Rust 0.1.4 · `laravel::queue::fake` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/queue/fn.fake.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#72)

[laravel](../index.md)::[queue](index.md)

# Function fake 

[Source](https://docs.rs/crate/laravel-rust-queue/0.1.4/source/src/queue/fake.rs#72)

``` rust
pub fn fake() -> QueueFake
```

Record this application’s dispatched jobs without pushing or running them.

Keep the returned handle alive while you exercise the application. Dropping the handle removes this fake, and any enclosing fake becomes active again. The newest fake controls dispatch, even when it fakes only certain jobs. HTTP requests, console commands, and application scopes share the same fake, but separate applications never share one.

The fake still encodes each recorded job. Assertions that read a job, such as [`assert_pushed_where`](struct.QueueFake.md#method.assert_pushed_where "method laravel::queue::QueueFake::assert_pushed_where"), decode the job as a worker would, so a job that the queue can’t read back fails them. These assertions see the job’s models as you dispatched them, without their relationships and without a database query.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.

``` rust
use laravel::{Application, queue};

#[derive(laravel::queue::Queueable)]
struct ProcessPodcast {
    podcast_id: i64,
}

#[queue::job]
impl ProcessPodcast {
    async fn handle(self) {}
}

let app = Application::configure()
    .replace_env(laravel::config::Env::default())
    .create();

app.scope(async || {
    let queue = queue::fake();

    ProcessPodcast { podcast_id: 42 }
        .dispatch()
        .on_queue("podcasts")
        .await
        .unwrap();

    queue.assert_pushed::<ProcessPodcast>();
    queue.assert_pushed_where::<ProcessPodcast>(|job| {
        job.podcast_id == 42 && job.queue() == "podcasts"
    });
})
```
