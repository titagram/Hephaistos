> Laravel Rust 0.1.4 · `laravel::config::opentelemetry` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/opentelemetry/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#27)

[laravel](../../index.md)::[config](../index.md)

# Module opentelemetry 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#27)

The `opentelemetry` configuration section. Needs the `opentelemetry` feature.

<a id="spans"></a>

## [§](#spans)Spans

With the `opentelemetry` feature, Laravel exports these spans and follows OpenTelemetry’s semantic conventions for their attributes:

| Span                                                                                              | Name                                                                                                                     | Attributes                                                                                                                                                                                                                                                                                                                                        |
|---------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Each request, except to the health route                                                          | The method and route, or the method alone when no route matches. A non-standard method, such as `PURGE`, is named `HTTP` | `http.request.method`, `http.request.method_original` for non-standard methods, `http.route`, `url.path`, `url.scheme`, and `http.response.status_code`. A `5xx` response marks the span as failed                                                                                                                                                |
| Each attempt of an outgoing request, as siblings under the caller’s span                          | The method, or `HTTP` for a non-standard method                                                                          | `http.request.method`, `http.request.method_original` for non-standard methods, `http.request.resend_count` on each retry, `url.full` without credentials and with each query value replaced by `REDACTED`, `server.address`, `server.port`, and `http.response.status_code`. A `4xx` or `5xx` response, or no response, marks the span as failed |
| Each console command, except long-running ones such as `serve`, `schedule:work`, and `queue:work` | The command’s name                                                                                                       | `process.exit.code`. A nonzero exit code marks the span as failed                                                                                                                                                                                                                                                                                 |
| Each attempt of a queued job                                                                      | The job’s name                                                                                                           | `messaging.system`, `messaging.operation.name` and `messaging.operation.type` (`process`), `messaging.destination.name` for the queue, and `messaging.message.id` for the job’s ID. `messaging.system` is `aws_sqs` on SQS and Laravel Cloud, and the connection’s driver otherwise. A failed attempt marks the span as failed                    |
| Each scheduled task                                                                               | The task’s description                                                                                                   | A failed task marks the span as failed                                                                                                                                                                                                                                                                                                            |
| Each tick                                                                                         | The tick’s name                                                                                                          | A failed tick marks the span as failed                                                                                                                                                                                                                                                                                                            |
| Each background task started with `task::background`                                              | `background`                                                                                                             | A failed background task marks the span as failed                                                                                                                                                                                                                                                                                                 |
| Each advance of a workflow run                                                                    | `workflow` and the workflow’s name                                                                                       | `workflow.name` and `workflow.run`. A failed run marks the span as failed                                                                                                                                                                                                                                                                         |
| Each attempt of a workflow step                                                                   | `step` and the step’s name                                                                                               | `workflow.name`, `workflow.run`, `workflow.step`, and `workflow.attempt`. A failed attempt marks the span as failed                                                                                                                                                                                                                               |
| Each database query                                                                               | The SQL operation and table, such as `SELECT orders`, or the operation alone when no table applies                       | `db.system.name`, `db.operation.name`, `db.collection.name` when a table applies, and `db.query.text`, with each literal replaced by `?` and placeholders as written, or without it when the SQL can’t be parsed. A failed query marks the span as failed                                                                                         |
| Each cache operation                                                                              | `cache.get`, `cache.put`, `cache.remove`, `cache.increment`, or `cache.flush`                                            | `cache.store`, `cache.key`, and `cache.hit` for a read. A failed operation marks the span as failed                                                                                                                                                                                                                                               |
| Each Redis command or pipeline                                                                    | The command, or `PIPELINE`                                                                                               | `db.system.name` and `db.operation.name`, without the arguments. A failed command marks the span as failed                                                                                                                                                                                                                                        |
| Each mail render and transport call                                                               | `mail.render` or `mail.send`                                                                                             | `mail.mailer`, `mail.transport`, `mail.message.id`, `mail.recipients` as a count, and `mail.provider.message_id`, without addresses, subjects, or bodies                                                                                                                                                                                          |
| Each SMS send                                                                                     | `sms.send`                                                                                                               | `sms.sender`, `sms.driver`, `sms.message.id`, and `sms.provider.message_id`, without phone numbers or bodies                                                                                                                                                                                                                                      |

<a id="failures"></a>

## [§](#failures)Failures

A failed span records `error.type` and a status description. When a framework error is anywhere in the failure’s chain, even inside the application’s own context, they describe it without its message, which can quote a bound value, an address, or a response body:

| Failure                                                                      | `error.type`                                                                                          | Description                                |
|------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------|
| A database query                                                             | The SQLSTATE, such as `22P02`, the MySQL error number, or `_OTHER`, also in `db.response.status_code` | `database error 22P02`                     |
| A Redis command                                                              | The error’s prefix, such as `WRONGTYPE`, also in `db.response.status_code`, or `_OTHER`               | `redis error WRONGTYPE`                    |
| An outgoing request’s response                                               | The status, such as `404`                                                                             | `HTTP 404`                                 |
| An outgoing request without a response                                       | `timeout`, `connection_refused`, `tls`, `dns`, or `_OTHER`                                            | The same value                             |
| An outgoing request’s body that isn’t the expected JSON                      | `decode`                                                                                              | `HTTP response decode failed`              |
| A Resend or Telnyx rejection                                                 | The status, such as `422`                                                                             | `Resend rejected the email with HTTP 422`  |
| A cache read whose value can’t be decoded                                    | `decode`                                                                                              | `cache decode failed`                      |
| A JSON error, which can quote the value                                      | `json`                                                                                                | `JSON error`                               |
| A request’s `5xx` response without an error, or an `abort` without a message | The status, such as `502`                                                                             | The status’s reason, such as `Bad Gateway` |
| A command’s or scheduled process’s failing exit code                         | The code, such as `3`                                                                                 | `exited with code 3`                       |
| A scheduled process that a signal ended                                      | `signal`                                                                                              | `the process exited with a signal`         |
| A scheduled task that only a listener failed                                 | `_OTHER`                                                                                              | `a listener of the task failed`            |
| Any other error                                                              | `_OTHER`                                                                                              | The error’s message                        |

The logs and error reporting still receive the full error.

<a id="span-events"></a>

## [§](#span-events)Span events

A log line inside a span becomes an event of the span. The application’s own lines are exported as written. Other libraries’ lines, such as SQLx’s statement lines, which quote the SQL with its literals, stay in the local log.

Laravel’s lines export only these fields: `action`, `asset`, `attachments`, `attempt`, `batch`, `callback`, `channel`, `channels`, `dialect`, `duration_ms`, `error`, `event`, `exit_code`, `id`, `job`, `key`, `location`, `mailable`, `mailer`, `method`, `path`, `program`, `queue`, `reason`, `route`, `sender`, `socket`, `socket_id`, `spans`, `sql`, `stack`, `status`, `step`, and `store`. Every line that carries an error exports the error’s summary as its `error` and in place of the error’s text in its message, so an error report’s event for a failed query reads `database error 22P02`. The log transports’ previews of a message’s addresses, subject, and body stay in the local log.

<a id="other-fields"></a>

## [§](#other-fields)Other fields

Spans also keep the fields that log lines show, such as the request’s `id`. A request’s span ends when the server has sent the whole response, including a streamed body. A queue worker sends no spans for its own upkeep, so an idle worker sends nothing, and the scheduler sends none for its overlap locks and runner claims. A scheduled task’s `when` and `skip` filters are traced under `schedule:run`.

<a id="trace-context"></a>

## [§](#trace-context)Trace context

When a request has valid W3C Trace Context headers, `traceparent` and `tracestate`, its spans continue the trace that the headers name and follow that trace’s sampling decision. A request without the headers, or with invalid headers, starts a new trace. Any client can send the headers, but they change only how the tracing tool groups the request’s spans. Outgoing requests send the headers for their own spans.

A queued job stores the trace context of the span that dispatched it, so each attempt, including each retry, is a span in the dispatching trace. The next job in a chain continues the trace of the job before it. A job dispatched outside any span starts a new trace on each attempt.

A scheduled task’s process gets the task span’s trace context in its `TRACEPARENT` and `TRACESTATE` variables. A command that starts outside any span continues the trace those variables name, so a scheduled command’s span is a child of its task’s span.

<a id="shutdown"></a>

## [§](#shutdown)Shutdown

By default, the exporter sends a batch of spans every five seconds. It also exports the waiting spans when the server stops, and when `Application::run` returns after the command and its background work finish. Each of these final exports waits at most five seconds.

If your application installs the logger itself, keep the logger’s guard alive until the application stops. Set the exporter’s transport variables, such as `OTEL_EXPORTER_OTLP_TIMEOUT`, in the process’s environment too, because nothing loads `.env` into it in that case.

<a id="structs"></a>

## Structs

[OpenTelemetry](struct.OpenTelemetry.md)  
Where and how the application exports traces to OpenTelemetry.

<a id="enums"></a>

## Enums

[Sampler](enum.Sampler.md)  
Which traces the exporter keeps, as `OTEL_TRACES_SAMPLER` names them.
