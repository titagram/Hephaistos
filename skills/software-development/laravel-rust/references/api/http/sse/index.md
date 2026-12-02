> Laravel Rust 0.1.4 · `laravel::http::sse` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/sse/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/mod.rs#21)

[laravel](../../index.md)::[http](../index.md)

# Module sse 

[Source](https://docs.rs/crate/laravel-rust-http/0.1.4/source/src/http/mod.rs#21)

Server-sent events, for pushing updates to a page as they happen, such as tasks added by other users or a job’s progress.

An [`EventStream`](struct.EventStream.md "struct laravel::http::sse::EventStream") is a response that sends [`Event`](struct.Event.md "struct laravel::http::sse::Event")s over one long-lived connection. The browser reads them with its `EventSource` API or the `@laravel/stream` hooks. To learn more, check out the responses guide’s section on [event streams](../../../manual/responses.md#event-streams).

<a id="structs"></a>

## Structs

[Event](struct.Event.md)  
One server-sent event. It holds data, usually with a name that the page listens for.

[EventData](struct.EventData.md)  
An event’s data: text, `Html`, a view, or JSON wrapped in [`Json`](../struct.Json.md "struct laravel::http::Json"). A view renders as its event is sent.

[EventStream](struct.EventStream.md)  
A stream of server-sent events, sent as a response.

[Sender](struct.Sender.md)  
Sends an [`EventStream::channel`](struct.EventStream.md#method.channel "associated function laravel::http::sse::EventStream::channel") response’s events.
