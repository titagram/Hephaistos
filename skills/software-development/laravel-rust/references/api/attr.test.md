> Laravel Rust 0.1.4 · `laravel::test` · [Rustdoc ufficiale](https://docs.rs/laravel-rust/0.1.4/laravel/attr.test.html) · [Sorgente Rust](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#107)

[laravel](index.md)

# Attribute Macro test 

[Source](https://docs.rs/crate/laravel-rust-macros/0.1.4/source/src/lib.rs#107)

``` rust
#[test]
```

Run a synchronous or asynchronous unit test, or an application test.

A test with no arguments runs without an application. A test that takes an `Application` argument gets a new application, booted, and its helpers run in that application’s scope. The application comes from `app::testing::create` by default. To use another factory, write `#[laravel::test(app = path::to::factory)]`. A test that names a factory runs in its application’s scope even without the argument, so it may leave the argument out when it only calls functions such as `laravel::config()`.

Async tests run on a current-thread Tokio runtime. Return values and attributes such as `#[should_panic]` and `#[ignore]` work as they do in ordinary Rust tests.

``` rust
#[laravel::test]
fn arithmetic() {
    assert_eq!(2 + 2, 4);
}

#[laravel::test]
async fn asynchronous_work() -> laravel::Result<()> {
    Ok(())
}
```

``` rust
use laravel::Application;
use laravel::testing::MakesHttpRequests;

#[laravel::test(app = create)]
async fn health_check(app: Application) {
    app.get("/up").await.assert_ok();
}
```

[ⓘ](attr.test.md)

``` rust
#[laravel::test]
async fn too_many_arguments(a: laravel::Application, b: laravel::Application) {}
```
