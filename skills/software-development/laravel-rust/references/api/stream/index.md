> Laravel Rust 0.1.4 · `laravel::stream` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/stream/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust/0.1.4/source/src/stream.rs#1)

[laravel](../index.md)

# Module stream 

[Source](https://docs.rs/crate/laravel-rust/0.1.4/source/src/stream.rs#1)

Streams: values that arrive over time, such as the events of an [`EventStream`](../http/sse/struct.EventStream.md "struct laravel::http::sse::EventStream").

A [`Stream`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html "trait laravel::stream::Stream") is the async version of an `Iterator`, so you may have to wait for each value. [`StreamExt`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.StreamExt.html "trait laravel::stream::StreamExt") gives every stream its methods, such as `map`, `filter`, `then`, and `chain`. Like any trait’s methods, you can call them only where `StreamExt` is imported. [`TryStreamExt`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.TryStreamExt.html "trait laravel::stream::TryStreamExt") adds methods for streams of `Result`s, such as `try_collect`.

These traits come from the `futures-util` crate. Laravel re-exports them, so an application doesn’t need to depend on that crate.

``` rust
use laravel::stream::{self, StreamExt};

let doubled: Vec<u32> = stream::iter([1, 2, 3]).map(|n| n * 2).collect().await;

assert_eq!(doubled, [2, 4, 6]);
```

To write a stream as a loop, use [`stream!`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/macro.stream.html "macro laravel::stream::stream") and `yield` each value. The loop runs as the stream is read, so it may `.await` between values:

``` rust
use laravel::stream::{StreamExt, stream};

let countdown = stream! {
    for n in (1..=3).rev() {
        yield n;
    }
};

assert_eq!(countdown.collect::<Vec<_>>().await, [3, 2, 1]);
```

[`try_stream!`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/macro.try_stream.html "macro laravel::stream::try_stream") makes a stream of `Result`s, so the loop may use `?`. The stream sends the error as its last item:

``` rust
use std::num::ParseIntError;

use laravel::stream::{TryStreamExt, try_stream};

let numbers = try_stream! {
    for line in ["1", "2", "three"] {
        yield line.parse::<u32>()?;
    }
};
let numbers: Result<Vec<u32>, ParseIntError> = numbers.try_collect().await;

assert!(numbers.is_err());
```

These macros come from the `async-stream` crate.

Methods that stream rows, such as a query’s `cursor` and `chunk_by_id`, return a [`BoxStream`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/type.BoxStream.html "type laravel::stream::BoxStream"), so a function that takes their stream can name its type:

``` rust
use laravel::model::model;
use laravel::stream::{BoxStream, TryStreamExt};

#[model]
pub struct Post {
    pub id: i64,
    pub title: String,
}

async fn titles(mut pages: BoxStream<'static, laravel::Result<Vec<Post>>>) -> laravel::Result<Vec<String>> {
    let mut titles = Vec::new();
    while let Some(page) = pages.try_next().await? {
        titles.extend(page.into_iter().map(|post| post.title));
    }

    Ok(titles)
}

let titles = titles(Post::query().chunk_by_id(100)).await?;
```

<a id="macros"></a>

## Macros

[stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/macro.stream.html)  
Asynchronous stream

[try_stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/macro.try_stream.html)  
Asynchronous fallible stream

<a id="traits"></a>

## Traits

[Stream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html)  
A stream of values produced asynchronously.

[StreamExt](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.StreamExt.html)  
An extension trait for `Stream`s that provides a variety of convenient combinator functions.

[TryStreamExt](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.TryStreamExt.html)  
Adapters specific to `Result`-returning streams

<a id="functions"></a>

## Functions

[empty](https://docs.rs/laravel-rust/0.1.4/laravel/stream/fn.empty.html)  
Creates a stream which contains no elements.

[iter](https://docs.rs/laravel-rust/0.1.4/laravel/stream/fn.iter.html)  
Converts an `Iterator` into a `Stream` which is always ready to yield the next value.

[once](https://docs.rs/laravel-rust/0.1.4/laravel/stream/fn.once.html)  
Creates a stream of a single element.

<a id="types"></a>

## Type Aliases

[BoxStream](https://docs.rs/laravel-rust/0.1.4/laravel/stream/type.BoxStream.html)  
An owned dynamically typed [`Stream`](https://docs.rs/laravel-rust/0.1.4/laravel/stream/trait.Stream.html "trait laravel::stream::Stream") for use in cases where you can’t statically type your result or need to add some indirection.
