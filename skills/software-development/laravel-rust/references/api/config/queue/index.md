> Laravel Rust 0.1.4 · `laravel::config::queue` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/config/queue/index.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#28)

[laravel](../../index.md)::[config](../index.md)

# Module queue 

[Source](https://docs.rs/crate/laravel-rust-core/0.1.4/source/src/config/mod.rs#28)

The `queue` configuration section, which holds the named connections that keep queued jobs, and says where failed jobs are kept.

<a id="structs"></a>

## Structs

[AwsCredentials](struct.AwsCredentials.md)  
An AWS access key. The `Debug` output shows only the key’s ID.

[CloudQueue](struct.CloudQueue.md)  
A connection to Laravel Cloud’s managed queues, with the `cloud` driver. Needs the `sqs` feature.

[CustomConnection](struct.CustomConnection.md)  
A connection that uses a driver the application or a package registers by name.

[DatabaseBatches](struct.DatabaseBatches.md)  
The two database tables where batches are kept, with one row for each batch and one row for each of its jobs.

[DatabaseFailedJobs](struct.DatabaseFailedJobs.md)  
The database table where failed jobs are kept.

[DatabaseQueue](struct.DatabaseQueue.md)  
A connection that keeps jobs in a database table, with the `database` driver.

[Queue](struct.Queue.md)  
The named queue connections, each using a driver, and where failed jobs and batches are kept.

[RedisQueue](struct.RedisQueue.md)  
A connection that keeps jobs in Redis through a named Redis connection, with the `redis` driver. Needs the `redis` feature.

[SqsOverflow](struct.SqsOverflow.md)  
The cache store where an SQS connection keeps payloads that are too large for an SQS message.

[SqsQueue](struct.SqsQueue.md)  
A connection that keeps jobs in Amazon SQS queues, with the `sqs` driver. Needs the `sqs` feature.

<a id="enums"></a>

## Enums

[ConnectionConfig](enum.ConnectionConfig.md)  
Where a named connection keeps its jobs.

[FailedJobs](enum.FailedJobs.md)  
Where jobs that have failed for good are kept.
