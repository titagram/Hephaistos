> Laravel Rust 0.1.4 · `laravel::storage::write_stream` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/storage/fn.write_stream.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#360)

[laravel](../index.md)::[storage](index.md)

# Function write_stream 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/storage.rs#360)

``` rust
pub fn write_stream<S, E>(
    path: &str,
    stream: S,
) -> impl Future<Output = Result<(), Error>> + Sendwhere
    S: Stream<Item = Result<Bytes, E>> + Send + 'static,
    E: Into<Error> + 'static,
```

Writes a stream to `path` on the default disk. See [`Disk::write_stream`](struct.Disk.md#method.write_stream "method laravel::storage::Disk::write_stream").

<a id="errors"></a>

## [§](#errors)Errors

Fails when the default disk can’t be resolved, or when [`Disk::write_stream`](struct.Disk.md#method.write_stream "method laravel::storage::Disk::write_stream") fails.

<a id="panics"></a>

## [§](#panics)Panics

Panics outside an application context.
