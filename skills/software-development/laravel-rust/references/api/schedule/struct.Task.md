> Laravel Rust 0.1.4 · `laravel::schedule::Task` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/struct.Task.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#33)

[laravel](../index.md)::[schedule](index.md)

# Struct Task 

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#33)

``` rust
pub struct Task { /* private fields */ }
```

One scheduled callback, application command, program, or shell command.

[`Schedule`](struct.Schedule.md "struct laravel::schedule::Schedule")’s methods return a `&mut Task`, which you chain to set the task’s frequency, constraints, locks, output, and hooks. An invalid task stops the application from starting. Tasks run concurrently unless you mark them [`blocking`](#method.blocking "method laravel::schedule::Task::blocking"), and `schedule:run` waits for every task it starts, and for the task’s hooks, before it exits.

<a id="implementations"></a>

## Implementations

<a id="implementations-list"></a>

<a id="impl-Task"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#12)

### `impl Task`

<a id="method.cron"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#26)

#### `pub fn cron(&mut self, expression: impl AsRef<str>) -> &mut Task`

Replace the task’s schedule with a five-field cron expression, evaluated in UTC.

The expression has no seconds or years field. When both the day-of-month and day-of-week fields are restricted, a day that matches either field runs the task.

Fields support lists, ranges, steps, month and weekday names, and the `L`, `W`, and `#` calendar expressions, but not aliases such as `@daily`.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async {}).cron("*/5 8-17 * * MON-FRI");
});
```

<a id="method.every_minute"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#41)

#### `pub fn every_minute(&mut self) -> &mut Task`

Run every minute.

<a id="method.every_second"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#52)

#### `pub fn every_second(&mut self) -> &mut Task`

Repeat every second within each eligible minute.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async {}).every_second().weekdays();
});
```

<a id="method.every_two_seconds"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#57)

#### `pub fn every_two_seconds(&mut self) -> &mut Task`

Repeat every two seconds within each eligible minute.

<a id="method.every_five_seconds"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#62)

#### `pub fn every_five_seconds(&mut self) -> &mut Task`

Repeat every five seconds within each eligible minute.

<a id="method.every_ten_seconds"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#67)

#### `pub fn every_ten_seconds(&mut self) -> &mut Task`

Repeat every ten seconds within each eligible minute.

<a id="method.every_fifteen_seconds"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#72)

#### `pub fn every_fifteen_seconds(&mut self) -> &mut Task`

Repeat every fifteen seconds within each eligible minute.

<a id="method.every_twenty_seconds"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#77)

#### `pub fn every_twenty_seconds(&mut self) -> &mut Task`

Repeat every twenty seconds within each eligible minute.

<a id="method.every_thirty_seconds"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#82)

#### `pub fn every_thirty_seconds(&mut self) -> &mut Task`

Repeat every thirty seconds within each eligible minute.

<a id="method.every_two_minutes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#92)

#### `pub fn every_two_minutes(&mut self) -> &mut Task`

Run every two minutes, starting at minute zero.

<a id="method.every_three_minutes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#97)

#### `pub fn every_three_minutes(&mut self) -> &mut Task`

Run every three minutes, starting at minute zero.

<a id="method.every_four_minutes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#102)

#### `pub fn every_four_minutes(&mut self) -> &mut Task`

Run every four minutes, starting at minute zero.

<a id="method.every_five_minutes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#107)

#### `pub fn every_five_minutes(&mut self) -> &mut Task`

Run every five minutes, starting at minute zero.

<a id="method.every_ten_minutes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#112)

#### `pub fn every_ten_minutes(&mut self) -> &mut Task`

Run every ten minutes, starting at minute zero.

<a id="method.every_fifteen_minutes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#117)

#### `pub fn every_fifteen_minutes(&mut self) -> &mut Task`

Run every fifteen minutes, starting at minute zero.

<a id="method.every_thirty_minutes"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#122)

#### `pub fn every_thirty_minutes(&mut self) -> &mut Task`

Run every thirty minutes, starting at minute zero.

<a id="method.weekdays"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#127)

#### `pub fn weekdays(&mut self) -> &mut Task`

Restrict the day-of-week field to Monday through Friday.

<a id="method.weekends"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#132)

#### `pub fn weekends(&mut self) -> &mut Task`

Restrict the day-of-week field to Saturday and Sunday.

<a id="method.sundays"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#137)

#### `pub fn sundays(&mut self) -> &mut Task`

Restrict the day-of-week field to Sunday.

<a id="method.mondays"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#142)

#### `pub fn mondays(&mut self) -> &mut Task`

Restrict the day-of-week field to Monday.

<a id="method.tuesdays"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#147)

#### `pub fn tuesdays(&mut self) -> &mut Task`

Restrict the day-of-week field to Tuesday.

<a id="method.wednesdays"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#152)

#### `pub fn wednesdays(&mut self) -> &mut Task`

Restrict the day-of-week field to Wednesday.

<a id="method.thursdays"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#157)

#### `pub fn thursdays(&mut self) -> &mut Task`

Restrict the day-of-week field to Thursday.

<a id="method.fridays"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#162)

#### `pub fn fridays(&mut self) -> &mut Task`

Restrict the day-of-week field to Friday.

<a id="method.saturdays"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#167)

#### `pub fn saturdays(&mut self) -> &mut Task`

Restrict the day-of-week field to Saturday.

<a id="method.hourly"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#172)

#### `pub fn hourly(&mut self) -> &mut Task`

Run at the start of every hour.

<a id="method.hourly_at"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#177)

#### `pub fn hourly_at(&mut self, minute: u8) -> &mut Task`

Run every hour at this minute, from 0 to 59.

<a id="method.every_two_hours"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#182)

#### `pub fn every_two_hours(&mut self) -> &mut Task`

Run every two hours, at minute zero.

<a id="method.every_three_hours"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#187)

#### `pub fn every_three_hours(&mut self) -> &mut Task`

Run every three hours, at minute zero.

<a id="method.every_four_hours"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#192)

#### `pub fn every_four_hours(&mut self) -> &mut Task`

Run every four hours, at minute zero.

<a id="method.every_six_hours"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#197)

#### `pub fn every_six_hours(&mut self) -> &mut Task`

Run every six hours, at minute zero.

<a id="method.daily"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#202)

#### `pub fn daily(&mut self) -> &mut Task`

Run every day at midnight UTC.

<a id="method.daily_at"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#207)

#### `pub fn daily_at(&mut self, time: impl AsRef<str>) -> &mut Task`

Run every day at a UTC `HH:MM` time.

<a id="method.at"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#214)

#### `pub fn at(&mut self, time: impl AsRef<str>) -> &mut Task`

Run at a UTC `HH:MM` time, keeping the expression’s day and month fields.

An invalid time stops the application from starting.

<a id="method.twice_daily"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#226)

#### `pub fn twice_daily(&mut self, first: u8, second: u8) -> &mut Task`

Run at two UTC hours each day, from 0 to 23, at minute zero.

<a id="method.twice_daily_at"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#231)

#### `pub fn twice_daily_at(&mut self, first: u8, second: u8, minute: u8) -> &mut Task`

Run at two UTC hours each day, from 0 to 23, at the given minute, from 0 to 59.

<a id="method.weekly"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#237)

#### `pub fn weekly(&mut self) -> &mut Task`

Run every Sunday at midnight.

<a id="method.weekly_on"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#250)

#### `pub fn weekly_on(&mut self, day: Weekday, time: impl AsRef<str>) -> &mut Task`

Run weekly on `day`, at a UTC `HH:MM` time.

``` rust
use laravel::schedule::Weekday;

laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.command("inspire").weekly_on(Weekday::Monday, "08:00");
});
```

<a id="method.days"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#263)

#### `pub fn days(&mut self, days: impl IntoIterator<Item = Weekday>) -> &mut Task`

Replace the day-of-week field with the given [`Weekday`](https://docs.rs/laravel-rust/0.1.4/laravel/schedule/enum.Weekday.html "enum laravel::time::Weekday") values.

``` rust
use laravel::schedule::Weekday;

laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.command("inspire").days([Weekday::Sunday, Weekday::Wednesday]);
});
```

<a id="method.monthly"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#268)

#### `pub fn monthly(&mut self) -> &mut Task`

Run on the first day of each month at midnight.

<a id="method.monthly_on"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#273)

#### `pub fn monthly_on(&mut self, day: u8, time: impl AsRef<str>) -> &mut Task`

Run monthly on a day from 1 to 31, at a UTC `HH:MM` time.

<a id="method.days_of_month"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#286)

#### `pub fn days_of_month(&mut self, days: impl IntoIterator<Item = u8>) -> &mut Task`

Run at midnight on the given days of each month, from 1 to 31.

Chain [`at`](#method.at "method laravel::schedule::Task::at") to run at another time.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.command("inspire").days_of_month([1, 15]).at("09:30");
});
```

<a id="method.twice_monthly"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#291)

#### `pub fn twice_monthly( &mut self, first: u8, second: u8, time: impl AsRef<str>, ) -> &mut Task`

Run on two days of each month, at a UTC `HH:MM` time.

<a id="method.last_day_of_month"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#296)

#### `pub fn last_day_of_month(&mut self, time: impl AsRef<str>) -> &mut Task`

Run on the last day of each month, at a UTC `HH:MM` time.

<a id="method.quarterly"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#301)

#### `pub fn quarterly(&mut self) -> &mut Task`

Run on the first day of January, April, July, and October, at midnight.

<a id="method.quarterly_on"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#306)

#### `pub fn quarterly_on(&mut self, day: u8, time: impl AsRef<str>) -> &mut Task`

Run on a day of January, April, July, and October, at a UTC `HH:MM` time.

<a id="method.yearly"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#311)

#### `pub fn yearly(&mut self) -> &mut Task`

Run on January 1st at midnight.

<a id="method.yearly_on"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/frequencies.rs#316)

#### `pub fn yearly_on( &mut self, month: u8, day: u8, time: impl AsRef<str>, ) -> &mut Task`

Run yearly on a month from 1 to 12 and a day from 1 to 31, at a UTC `HH:MM` time.

<a id="impl-Task-1"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#98)

### `impl Task`

<a id="method.name"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#128)

#### `pub fn name(&mut self, name: impl Into<String>) -> &mut Task`

Name the task for `schedule:list`, events, and error messages.

A callback task needs a name before it can use [`on_one_runner`](#method.on_one_runner "method laravel::schedule::Task::on_one_runner") or [`without_overlapping`](#method.without_overlapping "method laravel::schedule::Task::without_overlapping").

<a id="method.on_queue"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#139)

#### `pub fn on_queue(&mut self, queue: impl Into<String>) -> &mut Task`

Dispatch a scheduled [job](struct.Schedule.md#method.job "method laravel::schedule::Schedule::job") onto this queue instead of the job’s or connection’s default queue.

Setting `on_queue` on a task that isn’t a job stops the application from starting.

<a id="method.on_connection"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#148)

#### `pub fn on_connection(&mut self, connection: impl Into<String>) -> &mut Task`

Dispatch a scheduled [job](struct.Schedule.md#method.job "method laravel::schedule::Schedule::job") onto this queue connection instead of the default connection.

Setting `on_connection` on a task that isn’t a job stops the application from starting.

<a id="method.blocking"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#162)

#### `pub const fn blocking(&mut self) -> &mut Task`

Finish this task and its hooks before starting the tasks scheduled after it.

A blocking task doesn’t wait for tasks scheduled before it that are still running.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async {}).hourly().blocking();
});
```

<a id="method.on_one_runner"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#192)

#### `pub const fn on_one_runner(&mut self) -> &mut Task`

Run the task, and its sub-minute repeats, on only one server each minute.

The task needs a shared [cache store](struct.Schedule.md#method.use_cache "method laravel::schedule::Schedule::use_cache") that supports atomic locks, and a callback task needs a [name](#method.name "method laravel::schedule::Task::name"). This method doesn’t stop a run from overlapping the next minute’s run. To prevent that, also call [`without_overlapping`](#method.without_overlapping "method laravel::schedule::Task::without_overlapping").

The first invocation to reach the task claims the minute with a cache lock that lasts an hour and isn’t released when the task finishes. The others skip the task and dispatch `ScheduledTaskSkipped`. When a task’s constraints skip it, the task doesn’t claim the minute. If the store is missing, doesn’t support locks, or fails, the task doesn’t run and dispatches `ScheduledTaskFailed`.

Invocations identify a task by its name, cron expression, repeat interval, kind, and exact command and arguments, so give callbacks with different parameters different names. Every server needs the same store, cache prefix, and schedule, and their clocks must be synchronized. The `memory` store coordinates only within one process, and a `failover` store over independent backends can let two servers claim the same minute.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.use_cache("database");
    schedule.call(|| async {}).name("heartbeat").every_ten_seconds().on_one_runner();
});
```

<a id="method.without_overlapping"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#213)

#### `pub fn without_overlapping(&mut self) -> &mut Task`

Skip a run while an earlier run of the task still holds its overlap lock.

The lock expires after 24 hours if nothing releases it. A callback task needs a [name](#method.name "method laravel::schedule::Task::name").

The lock uses the same store and task identity as [`on_one_runner`](#method.on_one_runner "method laravel::schedule::Task::on_one_runner"). If the scheduler crashes, the lock stays in place until it expires or until `schedule:clear-cache` releases it. A run that the lock skips dispatches `ScheduledTaskSkipped` and runs no hooks. If the cache fails, the task fails instead of running without the lock.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async {}).name("sync").without_overlapping();
});
```

<a id="method.without_overlapping_for"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#231)

#### `pub fn without_overlapping_for( &mut self, duration: impl Into<ZonedDateTimeArithmetic>, ) -> &mut Task`

Skip a run while an earlier run holds the overlap lock, with a lock that expires after `duration`.

`duration` is a span such as `10.minutes()` or a `std::time::Duration`. The task holds the lock until its hooks finish, then releases it. The scheduler doesn’t renew the lock, so if the lock expires while the task is still running, another run can start.

``` rust
use laravel::time::ToSpan;

laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async {}).name("sync").without_overlapping_for(10.minutes());
});
```

<a id="method.args"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#248)

#### `pub fn args<I, S>(&mut self, arguments: I) -> &mut Task`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[OsString](https://doc.rust-lang.org/nightly/std/ffi/os_str/struct.OsString.html)\>,

Add arguments to an application command or a program, passed exactly as given.

The scheduler doesn’t quote, expand, or split the arguments, so they’re safe for values the application computes. Arguments on a callback or a shell command stop the application from starting.

``` rust
laravel::Application::configure().with_schedule(|schedule, config| {
    let team = format!("--team={}", config.app.name);
    schedule.command("reports:send").args([team]).weekly();
});
```

<a id="method.environments"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#260)

#### `pub fn environments<I, S>(&mut self, environments: I) -> &mut Task`

where I: [IntoIterator](https://doc.rust-lang.org/nightly/core/iter/traits/collect/trait.IntoIterator.html)\<Item = S\>, S: [Into](https://doc.rust-lang.org/nightly/core/convert/trait.Into.html)\<[String](https://doc.rust-lang.org/nightly/alloc/string/struct.String.html)\>,

Run only in these application environments, such as `["production"]`.

An empty list, the default, runs the task in every environment.

<a id="method.between"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#281)

#### `pub fn between( &mut self, start: impl AsRef<str>, end: impl AsRef<str>, ) -> &mut Task`

Run only between two UTC `HH:MM` times, inclusive.

A window may cross midnight, such as `between("22:00", "02:00")`. The scheduler compares the window with the minute `schedule:run` started in, so `between("08:00", "17:00")` includes the `17:00` run and its sub-minute repeats. An invalid time stops the application from starting.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.command("inspire").hourly().between("08:00", "17:00");
});
```

<a id="method.unless_between"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#288)

#### `pub fn unless_between( &mut self, start: impl AsRef<str>, end: impl AsRef<str>, ) -> &mut Task`

Skip runs between two UTC `HH:MM` times, inclusive.

The scheduler reads the times the same way as [`between`](#method.between "method laravel::schedule::Task::between").

<a id="method.when"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#312)

#### `pub fn when<H, Args>(&mut self, filter: H) -> &mut Task`

where H: [Callback](../container/trait.Callback.md)\<Args\>, \<H as [Callback](../container/trait.Callback.md)\<Args\>\>::[Output](../container/trait.Callback.md#associatedtype.Output): [FilterResult](trait.FilterResult.md),

Run the task only when an async predicate returns `true`.

The predicate returns `bool` or `laravel::Result<bool>`. It may take `Inject<T>` services and `Section<T>` config sections, which Laravel resolves when the scheduler checks the task. Every `when` predicate must return `true` for the task to run, and an error from a predicate fails the task.

``` rust
laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async {}).when(|| async { true }).daily();
});
```

<a id="method.skip"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#326)

#### `pub fn skip<H, Args>(&mut self, filter: H) -> &mut Task`

where H: [Callback](../container/trait.Callback.md)\<Args\>, \<H as [Callback](../container/trait.Callback.md)\<Args\>\>::[Output](../container/trait.Callback.md#associatedtype.Output): [FilterResult](trait.FilterResult.md),

Skip the task when an async predicate returns `true`.

`skip` takes the same predicates as [`when`](#method.when "method laravel::schedule::Task::when"). Every `when` predicate runs before any `skip` predicate.

<a id="method.before"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#339)

#### `pub fn before<H, Args>(&mut self, callback: H) -> &mut Task`

where H: [Callback](../container/trait.Callback.md)\<Args\>, \<H as [Callback](../container/trait.Callback.md)\<Args\>\>::[Output](../container/trait.Callback.md#associatedtype.Output): [CallbackResult](../container/trait.CallbackResult.md),

Run an async callback before the task.

If the callback returns an error, the task doesn’t run and fails.

<a id="method.after"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#365)

#### `pub fn after<H, Args>(&mut self, hook: H) -> &mut Task`

where H: [Listener](../event/trait.Listener.md)\<[TaskResult](struct.TaskResult.md), Args\>,

Run a hook after the task runs, whether it succeeds or fails, including when a `before` callback fails.

The hook takes `Event<TaskResult>`, then any `Inject<T>` services and `Section<T>` config sections. Hooks run in the order you add them, and an error from one hook doesn’t stop the next.

``` rust
use laravel::{event::Event, schedule::TaskResult};

laravel::Application::configure().with_schedule(|schedule, _| {
    schedule.call(|| async {}).after(|result: Event<TaskResult>| async move {
        tracing::info!(success = result.succeeded(), "task complete");
    });
});
```

<a id="method.on_success"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#376)

#### `pub fn on_success<H, Args>(&mut self, hook: H) -> &mut Task`

where H: [Listener](../event/trait.Listener.md)\<[TaskResult](struct.TaskResult.md), Args\>,

Run a hook after the task succeeds.

The hook takes the same arguments as an [`after`](#method.after "method laravel::schedule::Task::after") hook. An error from another hook doesn’t stop it.

<a id="method.on_failure"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#387)

#### `pub fn on_failure<H, Args>(&mut self, hook: H) -> &mut Task`

where H: [Listener](../event/trait.Listener.md)\<[TaskResult](struct.TaskResult.md), Args\>,

Run a hook after the task fails.

The hook takes the same arguments as an [`after`](#method.after "method laravel::schedule::Task::after") hook. Only the task’s own outcome triggers it, so an error from another hook doesn’t.

<a id="method.send_output_to"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#414)

#### `pub fn send_output_to(&mut self, path: impl Into<PathBuf>) -> &mut Task`

Write a process’s standard output and standard error to a file, replacing its contents.

A relative path resolves against the application’s base path. Without an output file, the scheduler discards the output. A callback has no process output, so an output file on a callback task stops the application from starting. Log from the callback instead.

<a id="method.append_output_to"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#423)

#### `pub fn append_output_to(&mut self, path: impl Into<PathBuf>) -> &mut Task`

Append a process’s standard output and standard error to a file.

The path resolves the same way as in [`send_output_to`](#method.send_output_to "method laravel::schedule::Task::send_output_to"), but the scheduler keeps the file’s existing contents.

<a id="trait-implementations"></a>

## Trait Implementations

<a id="trait-implementations-list"></a>

<a id="impl-Debug-for-Task"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#80)

### `impl Debug for Task`

<a id="method.fmt"></a>

[Source](https://docs.rs/crate/laravel-rust-schedule/0.1.4/source/src/schedule/task.rs#81)

#### `fn fmt(&self, f: &mut Formatter<'_>) -> Result<(), Error>`

Formats the value using the given formatter. [Read more](https://doc.rust-lang.org/nightly/core/fmt/trait.Debug.html#tymethod.fmt)
