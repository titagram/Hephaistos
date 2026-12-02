> Laravel Rust 0.1.4 · `laravel::http::client` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/mod.rs#4)

[laravel](../../index.md)::[http](../index.md)

# Module client 

[Source](https://docs.rs/crate/laravel-rust-client/0.1.4/source/src/http/mod.rs#4)

Outgoing HTTP requests, for when your application calls another service’s API, such as GitHub’s or a payment provider’s, and fakes of those requests for tests.

Start a request with a verb, chain its options, and await it:

``` rust
use laravel::http::client;
use laravel::time::ToSpan;

let user: User = client::get("https://api.github.com/user")
    .token(token)
    .accept_json()
    .ensure_successful()
    .await?
    .json()?;

client::post("https://example.com/users")
    .json(serde_json::json!({ "name": "Taylor" }))
    .retry(3, 100.milliseconds())
    .await?;
```

Awaiting a request returns its [`Response`](struct.Response.md "struct laravel::http::client::Response") with the body already read, whatever the status, unless the request calls [`ensure_successful`](struct.PendingRequest.md#method.ensure_successful "method laravel::http::client::PendingRequest::ensure_successful"). A failed request returns an [`Error`](enum.Error.md "enum laravel::http::client::Error"), which `?` converts into [`laravel::Error`](../../struct.Error.md "struct laravel::Error").

The module’s helpers, such as [`get`](fn.get.md "fn laravel::http::client::get"), send each request with the application’s [`Client`](struct.Client.md "struct laravel::http::client::Client"), which they look up when the request is sent. A [`Client`](struct.Client.md "struct laravel::http::client::Client") you construct yourself can also start requests, with its own settings and shared connections. Both work wherever the application’s other helpers do, and [`fake`](fn.fake.md "fn laravel::http::client::fake") answers requests from both in tests. To learn more, check out the [HTTP client guide](../../../manual/http-client.md).

<a id="modules"></a>

## Modules

[reqwest](https://docs.rs/laravel-rust/0.1.4/laravel/http/client/reqwest/index.html)  
reqwest

<a id="structs"></a>

## Structs

[Attachment](struct.Attachment.md)  
A file to [attach](struct.PendingRequest.md#method.attach "method laravel::http::client::PendingRequest::attach") to a request, which sends it in a multipart form.

[Backoff](struct.Backoff.md)  
How long a request waits between its attempts.

[Client](struct.Client.md)  
An HTTP client, which holds the defaults that outgoing requests start from, the hooks that see each request, and the connections the requests share.

[ConnectionError](struct.ConnectionError.md)  
A request that got no response.

[DecodeError](struct.DecodeError.md)  
A response whose body isn’t JSON of the expected type.

[FakeHandler](struct.FakeHandler.md)  
A fake for [`HttpFake::with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with").

[FakeResponse](struct.FakeResponse.md)  
A fake response’s status, headers, and body.

[HttpFake](struct.HttpFake.md)  
An active HTTP fake, with its patterns and the requests it answered.

[InvalidRequest](struct.InvalidRequest.md)  
A request that couldn’t be sent.

[PendingRequest](struct.PendingRequest.md)  
An outgoing request that is still being configured.

[Request](struct.Request.md)  
A request as it was sent, with its final URL, headers, body, and files.

[Response](struct.Response.md)  
A response to an outgoing request, with its body already read.

[SentFile](struct.SentFile.md)  
A file attached to a sent request, with its contents, for assertions.

[Sequence](struct.Sequence.md)  
Fake responses given in order.

[ServerSentEvent](struct.ServerSentEvent.md)  
One server-sent event, with its data, and with its name and ID when the server sent them.

[StreamedResponse](struct.StreamedResponse.md)  
A response whose body you read as it arrives, from [`PendingRequest::stream`](struct.PendingRequest.md#method.stream "method laravel::http::client::PendingRequest::stream").

<a id="enums"></a>

## Enums

[Error](enum.Error.md)  
Why an outgoing request failed.

<a id="functions"></a>

## Functions

[base_url](fn.base_url.md)  
Start a reusable request whose relative URLs resolve against `url`.

[delete](fn.delete.md)  
Start a `DELETE` request.

[failed_connection](fn.failed_connection.md)  
A fake that fails to connect, as an unreachable host would, for [`HttpFake::with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with").

[fake](fn.fake.md)  
Answer this application’s outgoing requests with fakes, and record them for assertions.

[get](fn.get.md)  
Start a `GET` request.

[head](fn.head.md)  
Start a `HEAD` request.

[is_permanent_status](fn.is_permanent_status.md)  
Whether an HTTP status refuses a request for good, so sending the request again can’t help.

[patch](fn.patch.md)  
Start a `PATCH` request.

[post](fn.post.md)  
Start a `POST` request.

[put](fn.put.md)  
Start a `PUT` request.

[request](fn.request.md)  
Start a request with any method.

[response](fn.response.md)  
Start a fake response for [`HttpFake::with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with"), as an empty `200`.

[sequence](fn.sequence.md)  
Start a sequence of fake responses for [`HttpFake::with`](struct.HttpFake.md#method.with "method laravel::http::client::HttpFake::with"), which gives one response, in order, to each request that the pattern matches.

<a id="types"></a>

## Type Aliases

[Fakes](type.Fakes.md)
