> Laravel Rust 0.1.4 · `laravel::config::logging` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/logging/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#24)

[laravel](../../index.md)::[config](../index.md)

# Module logging 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#24)

The `logging` configuration section.

<a id="lines"></a>

## [§](#lines)Lines

Each line carries the span of the work that wrote it:

- A `request` span, with the request’s `id`, `method`, `path`, and `route`.
- A `command` span, with the command’s name.
- A `scheduled_task` span, with the task’s description.
- A `job` span, with the job’s ID, name, connection, queue, and attempt.
- A `workflow` span, with the workflow’s name, run ID, and active step and attempt.

In the `json` format, each line is one JSON object:

``` text
{"time":"2026-11-26T01:34:45.210307Z","level":"info","message":"order shipped","target":"app::orders",
 "request":{"id":"7b8b…","method":"POST","path":"/orders","route":"/orders"},
 "fields":{"order_id":7},"context":{"tenant":"acme"}}
```

`time` is in UTC, and `level` is `trace`, `debug`, `info`, `warning`, or `error`. Each span of the work the line belongs to is an object named after the span, with the work’s name as `name`, such as `"job":{"name":"podcasts.process",…}`, and a request’s object has its `Cloud-Request-ID` header as `cloud_request_id`. Other spans are in `spans`, by name. The line’s own fields are in `fields`, and values added with [`context::add`](../../context/fn.add.md "fn laravel::context::add") are in `context`. A reported error’s line also has an `error` object with the error’s `type`, its `location`, and its `causes`, when it has any. When OpenTelemetry tracing is active, the line also includes `trace_id` and `span_id`.

The `laravel-cloud-socket` channel always writes these JSON lines, whatever its format.

When a command fails, the `stdout` and `stderr` channels leave out the reported error, because the command already displays it. Finished requests log on the `laravel::request` target at `info` with `APP_ENV=local` and at `debug` otherwise, since hosting platforms keep their own access logs. With `APP_ENV=local`, text lines on those channels show a finished request in a short form, such as `GET /users 200 12ms`. Files, JSON lines, and added layers keep the full fields.

Queries, cache operations, Redis commands, and mail also run in their own `debug` spans for tracing. The channels leave out those spans and their OpenTelemetry attributes. A layer added with [`with_logging`](../../foundation/struct.ApplicationBuilder.md#method.with_logging) receives every field. Field names are stable, but the wording of messages may change.

<a id="colors"></a>

## [§](#colors)Colors

Text lines on `stdout` and `stderr` are colored when they go to a terminal. Set `FORCE_COLOR=1` to keep colors when output is piped. A nonempty `NO_COLOR` turns colors off, even when `FORCE_COLOR` is set. Files and JSON lines are never colored.

<a id="structs"></a>

## Structs

[InvalidLogLevel](struct.InvalidLogLevel.md)  
The error for a log level that isn’t a level, or a filter that doesn’t parse.

[LogChannel](struct.LogChannel.md)  
A destination for log lines, with its own level and format when they differ from the defaults.

[LogLevel](struct.LogLevel.md)  
What’s logged, as a level or as a filter of levels per module.

[Logging](struct.Logging.md)  
The default log level and format, and the channels that receive each line.

<a id="enums"></a>

## Enums

[Destination](enum.Destination.md)  
Where a channel writes.

[LogFormat](enum.LogFormat.md)  
How each log line is written.
